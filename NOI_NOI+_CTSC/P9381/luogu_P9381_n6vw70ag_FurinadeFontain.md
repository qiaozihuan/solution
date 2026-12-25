~~第一次写大模拟的题解，好激动~~

~~本题只需要按题意模拟即可，本文到此结束（不是）~~

# 关于大模拟的一些小建议

1. 开始敲之前一定要仔细看题，先看上个两三遍起步，确保完全理解了题意再开工。

1. 必要的话可以把重要信息记录下来，理清思路。

1. 一些具体操作建议写到函数里，这样写出来代码更直观，主要是好调。

1. 马蜂一定要优雅，不要试图压行，否则你可能调疯（）

1. 变量名取的直观一点，同样是方便调试。

1. 要有耐心。

# 开始~~百年工程~~

个人比较习惯从一些基础操作开始写，感觉这样思路更清楚。

我这里为了直观好调试，取的变量名稍微有那么亿点点长（）

下文中的一些宏定义：

```cpp
#define NORTH 0
#define SOUTH 1
#define target_team (!source_team)
#define get_team(x) ((x)?"South":"North")
```


## 基本信息

通读全文后，可以发现对于每个角色，其信息包含「等级」、「种族」、「体力上限」、「体力值」、「ATK」、「DEF」、「主动技能等级」、「被动技能等级」、「武器类型」、「武器攻击力」、「技能加成」。其中等级貌似没什么用，其余部分写个结构体维护即可。不建议写一堆数组，这样看上去会有点乱（）

同时，Average 种族的主动技能是针对单个角色的持续效果，可以把流血量和剩余回合数一起存进来。

注意 「ATK」、「DEF」、「武器攻击力」、「技能加成」这几个都是实数，记得开 double。

```cpp
struct character{
    string Race; //种族
    char Weapon; //武器类型
    int Lv,MaxHP,HP,SkillLv,PassiveLv,BleedRound;
    //从左到右依次是：等级，体力上限，体力值，主动技能等级，被动技能等级，流血剩余回合数
    double ATK,DEF,WeaponATK,Bleed,SkillBonus;
    //ATK，DEF，武器攻击力，流血量，技能加成
    bool dead; //用来判断这个角色是否已死亡
};
```

对于每个队伍，全局信息包含「总人数」、「剩余存活人数」、「DEF 加成」、「ATK 加成」、「回合开始回血量」（这三个都取决于队伍角色的被动技能），同时为了方便判断接下来行动的角色，还需要存储一下下一个要进行行动的是哪个角色。

```cpp
struct team{
    character I[7];
    int next,memcnt,maxid;
    double defBonus,atkBonus,recoverBonus;
}Team[2];
```

## 输入信息

感觉输入部分的这个科学计数法和各种没用的字符串有点麻烦（）

实数要处理，~~不过你要是愿意手写个科学计数法表示小数也不是不行~~，没用的字符可以用快读或者 scanf 过滤。

注意被动技能总倍率是加起来的，并且不要在此时直接处理上限，否则后面角色死亡可能会造成被动技能倍率混乱。

```
void TeamInit(int team){
    Team[team].atkBonus=Team[team].defBonus=1;
    Team[team].recoverBonus=Team[team].memcnt=Team[team].maxid=Team[team].next=0;
}
void CharacterInit(int team,int id){
    cin>>Team[team].I[id].Race,r(Team[team].I[id].Lv),r(Team[team].I[id].MaxHP);
    Team[team].I[id].HP=Team[team].I[id].MaxHP;
    r(x1),r(x2);
    Team[team].I[id].ATK=x1*pow(10,x2);
    r(x1),r(x2);
    Team[team].I[id].DEF=x1*pow(10,x2);
    r(Team[team].I[id].SkillLv),r(Team[team].I[id].PassiveLv);
    ch=getchar();
    while(!isalpha(ch)) ch=getchar();
    Team[team].I[id].Weapon=ch;
    r(x1),r(x2);
    Team[team].I[id].WeaponATK=x1*pow(10,x2);
    if(Team[team].I[id].Race=="Weak"){
        double SkillBonus[6]={0,0.013,0.016,0.019,0.022,0.025};
        Team[team].recoverBonus+=SkillBonus[Team[team].I[id].PassiveLv];
    }else if(Team[team].I[id].Race=="Average"){
        double SkillBonus[6]={0,0.01,0.02,0.03,0.04,0.05};
        Team[team].defBonus+=SkillBonus[Team[team].I[id].PassiveLv];
    }else{
        double SkillBonus[6]={0,0.01,0.02,0.03,0.04,0.05};
        Team[team].atkBonus+=SkillBonus[Team[team].I[id].PassiveLv];
    }
    Team[team].memcnt++;
    Team[team].I[id].BleedRound=Team[team].I[id].Bleed=0;
    Team[team].I[id].SkillBonus=1;
}
void IO(){
    TeamInit(SOUTH),TeamInit(NORTH);
    cin>>Team[SOUTH].maxid>>Team[NORTH].maxid;
    for(rint i=1;i<=Team[SOUTH].maxid;i++){
        CharacterInit(SOUTH,i);
    }
    for(rint i=1;i<=Team[NORTH].maxid;i++){
        CharacterInit(NORTH,i);
    }
}
```


## 伤害部分

一些比较麻烦的分情况讨论建议拉出来单独写一个函数，其他的直接在造成伤害时运算即可。

### 种族克制

按照题意写即可，我这里是用函数加一堆 if 判断的，这样会直观一点。

```cpp
double RaceRestraint(int source_team,int source,int target){
    if(Team[source_team].I[source].Race=="Weak"){
        if(Team[target_team].I[target].Race=="Weak") return 1;
        if(Team[target_team].I[target].Race=="Average") return 0.9;
        if(Team[target_team].I[target].Race=="Strong") return 1.1;
    }
    if(Team[source_team].I[source].Race=="Average"){
        if(Team[target_team].I[target].Race=="Weak") return 1.1;
        if(Team[target_team].I[target].Race=="Average") return 1;
        if(Team[target_team].I[target].Race=="Strong") return 0.9;
    }
    if(Team[source_team].I[source].Race=="Strong"){
        if(Team[target_team].I[target].Race=="Weak") return 0.9;
        if(Team[target_team].I[target].Race=="Average") return 1.1;
        if(Team[target_team].I[target].Race=="Strong") return 1;
    }
    return 1;
}
```

### 方位加成

直接把每种结果存到一个数组里即可。

### 伤害计算

按照题目中的定义写出来计算出总伤害，然后给受伤角色减去对应的量。由于受伤后可能涉及到角色死亡，所以每次都要判断一下受伤角色的 HP 是否减到了 $0$ 以下。为了方便后面的输出， HP 降为负数后直接赋为 $0$。

```cpp
void Damage(int source_team,double BaseATK,int source,int target,int pos){
    double posadd[6]={1.25,1,0.75,0,0.75,1};
    double posBonus=posadd[pos];
    double ATKStrength=BaseATK*Team[source_team].I[source].SkillBonus*min(1.1,Team[source_team].atkBonus)*RaceRestraint(source_team,source,target)*posBonus;
    int damage=ATKStrength/(min(1.1,Team[target_team].defBonus)*Team[target_team].I[target].DEF);
    Team[target_team].I[target].HP-=damage;
    if(Team[target_team].I[target].HP<0) Team[target_team].I[target].HP=0;
    printf("%s %d took %d damage from %s %d -> %d/%d\n",get_team(target_team),target,damage,get_team(source_team),source,Team[target_team].I[target].HP,Team[target_team].I[target].MaxHP);
    JudgeDead(target_team,target);
}
```

### 死亡判断

角色死亡后，可能变化的值有「剩余存活人数」、「回合开始回血量」、「ATK 加成」、「DEF 加成」，需要处理好对应的变化。Average 和 Strong 种族的被动技能会在死后时效，记得在加成里面减去影响。

```cpp
void JudgeDead(int tg_team,int source){
    if(Team[tg_team].I[source].HP<=0){
        Team[tg_team].I[source].dead=true;
        Team[tg_team].memcnt--;
        if(Team[tg_team].I[source].Race=="Weak"){
            double SkillBonus[6]={0,0.013,0.016,0.019,0.022,0.025};
            Team[tg_team].recoverBonus-=SkillBonus[Team[tg_team].I[source].PassiveLv];
        }else if(Team[tg_team].I[source].Race=="Average"){
            double SkillBonus[6]={0,0.01,0.02,0.03,0.04,0.05};
            Team[tg_team].defBonus-=SkillBonus[Team[tg_team].I[source].PassiveLv];
        }else{
            double SkillBonus[6]={0,0.01,0.02,0.03,0.04,0.05};
            Team[tg_team].atkBonus-=SkillBonus[Team[tg_team].I[source].PassiveLv];
        }
    }
}
```

## 攻击和技能

### 普通攻击

还是比较简单的，直接按照定义算出伤害量即可，记得攻击后清空技能加成。

```cpp
void BasicAttack(int source_team,int source,int target,int pos){
    double BaseATK=Team[source_team].I[source].ATK*Team[source_team].I[source].WeaponATK;
    Damage(source_team,BaseATK,source,target,pos);
    Team[source_team].I[source].SkillBonus=1;
}
```

### 特殊攻击

#### B 类攻击

和普通攻击一样，只是多乘个 $125%$。

```cpp
double BaseATK=Team[source_team].I[source].ATK*Team[source_team].I[source].WeaponATK*1.25;
Damage(source_team,BaseATK,source,target,pos);
```

#### G 类攻击

最麻烦的一个。。。

首先要找出攻击目标左右两边最近的角色，这里写了两个简单的函数。

```cpp
int las[8]={0,3,1,5,2,0,4,0},nex[8]={0,2,4,1,6,3,0,0};
in int West(int team,int id){
    if(!id) return -1;
    if(Team[team].I[las[id]].dead||las[id]>Team[team].maxid) return West(team,las[id]);
    return las[id];
}
in int East(int team,int id){
    if(!id) return -1;
    if(Team[team].I[nex[id]].dead||nex[id]>Team[team].maxid) return East(team,nex[id]);
    return nex[id];
}
```

同时要统计合法的目标数来计算伤害，记得如果没有合法目标就不要乱打伤害了（）同时技能加成是在整个攻击结束后才清空，不是只对第一个角色有效~~，我因为这个调了半个小时~~。

```cpp
int east=East(target_team,target),west=West(target_team,target);
int cnt=1+(east>0)+(west>0);
double BaseATK=Team[source_team].I[source].ATK*Team[source_team].I[source].WeaponATK*1.35/cnt;
Damage(source_team,BaseATK,source,target,pos);
if(west>0) Damage(source_team,BaseATK,source,west,pos);
if(east>0) Damage(source_team,BaseATK,source,east,pos);
```

#### M 类攻击

和上面那个差不多。

```cpp
int east=East(target_team,target),west=West(target_team,target);
double BaseATK=Team[source_team].I[source].ATK*Team[source_team].I[source].WeaponATK*1.15;
Damage(source_team,BaseATK,source,target,pos);
BaseATK=Team[source_team].I[source].ATK*Team[source_team].I[source].WeaponATK*0.23;
if(west>0) Damage(source_team,BaseATK,source,west,pos);
if(east>0) Damage(source_team,BaseATK,source,east,pos);
```

#### 总代码

```cpp
void SpAttack(int source_team,int source,int target,int pos){
    switch(Team[source_team].I[source].Weapon){
        case 'B':{
            double BaseATK=Team[source_team].I[source].ATK*Team[source_team].I[source].WeaponATK*1.25;
            Damage(source_team,BaseATK,source,target,pos);
            break;
        }
        case 'G':{
            int east=East(target_team,target),west=West(target_team,target);
            int cnt=1+(east>0)+(west>0);
            double BaseATK=Team[source_team].I[source].ATK*Team[source_team].I[source].WeaponATK*1.35/cnt;
            Damage(source_team,BaseATK,source,target,pos);
            if(west>0) Damage(source_team,BaseATK,source,west,pos);
            if(east>0) Damage(source_team,BaseATK,source,east,pos);
            break;
        }
        case 'M':{
            int east=East(target_team,target),west=West(target_team,target);
            double BaseATK=Team[source_team].I[source].ATK*Team[source_team].I[source].WeaponATK*1.15;
            Damage(source_team,BaseATK,source,target,pos);
            BaseATK=Team[source_team].I[source].ATK*Team[source_team].I[source].WeaponATK*0.23;
            if(west>0) Damage(source_team,BaseATK,source,west,pos);
            if(east>0) Damage(source_team,BaseATK,source,east,pos);
            break;
        }
    }
    Team[source_team].I[source].SkillBonus=1;
}
```

### 主动技能

按照题意计算即可。注意 Weak 种族回血那部分要特判一下，如果目标体力已满就不需要回血也不需要输出，直接 return 调。

```cpp
void Skill(int source_team,int source,int target){
    if(Team[source_team].I[source].Race=="Weak"){
        printf("%s %d applied Weak skill to %s %d\n",get_team(source_team),source,get_team(source_team),target);
        if(Team[source_team].I[target].HP==Team[source_team].I[target].MaxHP) return;
        double SkillBonus[6]={0,0.1,0.12,0.15,0.17,0.2};
        int heal=Team[source_team].I[target].MaxHP*SkillBonus[Team[source_team].I[source].SkillLv];
        Team[source_team].I[target].HP+=heal;
        if(Team[source_team].I[target].HP>Team[source_team].I[target].MaxHP) Team[source_team].I[target].HP=Team[source_team].I[target].MaxHP;
        printf("%s %d recovered +%d hp -> %d/%d\n",get_team(source_team),target,heal,Team[source_team].I[target].HP,Team[source_team].I[target].MaxHP);
    }else if(Team[source_team].I[source].Race=="Average"){
        printf("%s %d applied Average skill to %s %d\n",get_team(source_team),source,get_team(target_team),target);
        double SkillBonus[6]={0,0.06,0.07,0.08,0.09,0.1};
        Team[target_team].I[target].BleedRound=3;
        Team[target_team].I[target].Bleed=SkillBonus[Team[source_team].I[source].SkillLv];
    }else if(Team[source_team].I[source].Race=="Strong"){
        printf("%s %d applied Strong skill to %s %d\n",get_team(source_team),source,get_team(source_team),target);
        double SkillBonus[6]={0,2.1,2.17,2.24,2.32,2.4};
        Team[source_team].I[target].SkillBonus=SkillBonus[Team[source_team].I[source].SkillLv];
    }
}
```

## 战斗部分

上面各种技能伤害之类的已经写好了，这部分直接调用上面的函数即可。

要注意的是：

1. 在回合开始时，执行本回合的队伍所有**体力值不满**的角色会恢复生命

1. 回合结束后，**对手**受到 Average 种族技能影响的角色会流血

1. 等到回合开始时再确定需要执行操作的角色，或者在此时判断一下当前要操作的角色是否存活，否则可能出现死人突然秽土转生起来打人的情况（）

```cpp
void Gaming(){
    cin>>t;
    for(rint i=1;i<=t;i++){
        cin>>opt;
        Recover(i&1);
        Team[i&1].next=next(i&1,Team[i&1].next);
        if(opt=="Basicattack"){
            r(target),r(atkpos),r(ddgpos);
            BasicAttack(i&1,Team[i&1].next,target,mod(atkpos-ddgpos));
        }else if(opt=="Specialattack"){
            r(target),r(atkpos),r(ddgpos);
            SpAttack(i&1,Team[i&1].next,target,mod(atkpos-ddgpos));
        }else{
            r(target);
            Skill(i&1,Team[i&1].next,target);
        }
        Bleeding(!(i&1));
        GetHP(NORTH);
        GetHP(SOUTH);
        putchar('\n');
    }
}
```

## 胜负判断

看一下每个队伍的存活角色数，然后输出即可。注意如果双方都没有全员倒下，那么本局胜负未分，不需要执行本段。

```cpp
void GameEnding(){
    if(!Team[NORTH].memcnt){
        puts("Team South won.");
    }else if(!Team[SOUTH].memcnt){
        puts("Team North won.");
    }
}
```

此时，你已经完成了每一部分的代码，只需要拼接起来并耐心调试即可。
