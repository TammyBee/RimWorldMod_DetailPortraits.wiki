# JobとToil番号について
[左辺(描画条件)](https://github.com/TammyBee/RimWorldMod_DetailPortraits/wiki/%E5%B7%A6%E8%BE%BA(%E6%8F%8F%E7%94%BB%E6%9D%A1%E4%BB%B6)%E3%81%AE%E4%B8%80%E8%A6%A7)のToil番号について補足が必要だと思ったので作ったページです。  
ただし、ある程度プログラムが読める人に向けて書いてあります。  
雰囲気で掴んでるため、多少間違っている可能性があります。
## 必要なもの
- [dnSpy](https://github.com/0xd4d/dnSpy/releases) (要.NET Framework 4.7.2)
- Assembly-CSharp.dll  
  「C:\Program Files (x86)\Steam\steamapps\common\RimWorld\RimWorldWin64_Data\Managed」内にあります(環境により異なります)。  
  これをdnSpyで開いて、JobDriver_XXXクラスのMakeNewToilsメソッドの中身を確認します。
## 用語
### Job
現在Pawnが行っている仕事。  
(例) 研究(研究中)、食事(TargetA を摂っている)、嘔吐(吐いている)等
### Toil
仕事のうちの一つの作業。
一つのJobは複数の作業(Toil)に分割される。  
Jobの`JobDef`の`<driverClass>`で指定された`JobDriver_XXX`クラスの`MakeNewToils`メソッドで生成される。  
## 例
### 例1:研究
研究中に画像を変更したい。
1. JobDriverクラスの確認(XML)  
研究というJobは、`Research`という`JobDef`で定義され、`<driverClass>`は`JobDriver_Research`クラスが指定されています。
```  
<!-- Defs/JobDefs/Jobs_Work.xml -->
<JobDef>
    <defName>Research</defName>
    <driverClass>JobDriver_Research</driverClass>
    <reportString>researching.</reportString>
    <allowOpportunisticPrefix>true</allowOpportunisticPrefix>
</JobDef>
```
2. MakeNewToilsメソッドの確認(dnSpy)  
`JobDriver_Research`クラスの`MakeNewToils`メソッドでは3つのToilが生成(yield returnの箇所)され、  
「研究設備への移動」「研究」「2Tick待機」のToilで構成されていることが分かります。  
```
// JobDriver_Research.MakeNewToils
protected override IEnumerable<Toil> MakeNewToils(){
    this.FailOnDespawnedNullOrForbidden(TargetIndex.A);
    yield return Toils_Goto.GotoThing(TargetIndex.A, PathEndMode.InteractionCell);
    Toil research = new Toil();
    research.tickAction = delegate(){
        Pawn actor = research.actor;
        float num = actor.GetStatValue(StatDefOf.ResearchSpeed, true);
        num *= this.TargetThingA.GetStatValue(StatDefOf.ResearchSpeedFactor, true);
        Find.ResearchManager.ResearchPerformed(num, actor);
        actor.skills.Learn(SkillDefOf.Intellectual, 0.1f, false);
        actor.GainComfortFromCellIfPossible();
    };
    research.FailOn(() => this.Project == null);
    research.FailOn(() => !this.Project.CanBeResearchedAt(this.ResearchBench, false));
    research.FailOnCannotTouch(TargetIndex.A, PathEndMode.InteractionCell);
    research.WithEffect(EffecterDefOf.Research, TargetIndex.A);
    research.WithProgressBar(TargetIndex.A, delegate{
        ResearchProjectDef project = this.Project;
        if (project == null){
            return 0f;
        }
        return project.ProgressPercent;
    }, false, -0.5f);
    research.defaultCompleteMode = ToilCompleteMode.Delay;
    research.defaultDuration = 4000;
    research.activeSkill = (() => SkillDefOf.Intellectual);
    yield return research;
    yield return Toils_General.Wait(2, TargetIndex.None);
    yield break;
}
```
3. 描画条件の設定(ゲーム内)  
左辺が「Job」、演算子が「=」、右辺が「Research(研究中)」の描画条件(条件Aとする)と、  
左辺が「Toil番号」、演算子が「=」、右辺が「1」の描画条件(条件Bとする)を追加します。  
条件Aだけの場合、研究設備への移動中でも画像が変更されてしまいます。  
そのため、「研究」という1番目(最初の作業は0番目)の作業(Toil)を行っているという条件Bを追加します。   
![2019-10-11_223910](https://user-images.githubusercontent.com/27909769/66656895-d0376500-ec79-11e9-8020-55ddaad0fe6d.png)

### 例2:食事
食事中に画像を変更したい。
1. JobDriverクラスの確認(XML)  
食事というJobは、`Ingest`という`JobDef`で定義され、`<driverClass>`は`JobDriver_Ingest`クラスが指定されています。  
```
<!-- Defs/JobDefs/Jobs_Misc.xml -->
<JobDef>
    <defName>Ingest</defName>
    <driverClass>JobDriver_Ingest</driverClass>
    <reportString>consuming TargetA.</reportString>
    <allowOpportunisticPrefix>true</allowOpportunisticPrefix>
</JobDef>
```
2. MakeNewToilsメソッドの確認(dnSpy)  
`JobDriver_Ingest`クラスの`MakeNewToils`メソッドでは例1と異なり、条件によってToilの個数が異なります。  
しかし、食事の作業(Toil)はどんな場合でも最後から2番目(最後の作業は最後から0番目)であるということが分かります。
```
// JobDriver_Ingest.MakeNewToils
protected override IEnumerable<Toil> MakeNewToils(){
    if (!this.usingNutrientPasteDispenser){
        this.FailOn(() => !this.IngestibleSource.Destroyed && !this.IngestibleSource.IngestibleNow);
    }
    Toil chew = Toils_Ingest.ChewIngestible(this.pawn, this.ChewDurationMultiplier, TargetIndex.A, TargetIndex.B).FailOn((Toil x) => !this.IngestibleSource.Spawned && (this.pawn.carryTracker == null || this.pawn.carryTracker.CarriedThing != this.IngestibleSource)).FailOnCannotTouch(TargetIndex.A, PathEndMode.Touch);
    foreach (Toil toil in this.PrepareToIngestToils(chew)){
        yield return toil;
    }
    yield return chew;
    yield return Toils_Ingest.FinalizeIngest(this.pawn, TargetIndex.A);
    yield return Toils_Jump.JumpIf(chew, () => this.job.GetTarget(TargetIndex.A).Thing is Corpse && this.pawn.needs.food.CurLevelPercentage < 0.9f);
    yield break;
}
```
3. 描画条件の設定(ゲーム内)  
左辺が「Job」、演算子が「=」、右辺が「Ingest(TargetA を摂っている)」の描画条件と、  
左辺が「Toil番号(後ろから)」、演算子が「=」、右辺が「2」の描画条件を追加します。  
![2019-10-11_231232](https://user-images.githubusercontent.com/27909769/66658525-9fa4fa80-ec7c-11e9-81e3-b747af75c355.png)

## 参考
- [SHORTTUTORIAL: How Pawns Think](https://github.com/roxxploxx/RimWorldModGuide/wiki/SHORTTUTORIAL:-How-Pawns-Think)