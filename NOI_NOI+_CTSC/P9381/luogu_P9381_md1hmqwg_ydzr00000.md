## 题目大意
有两个队伍，每个队伍有角色，然后还有角色信息、攻击类型等信息，每个回合先确定行动的人、然后确定行动，最后判断每个人的血量。

## 题解
### 信息
考虑我们有哪些类别的信息？

- 武器：类型、攻击力。
- 角色：种族、等级、当前体力、体力上限、基础攻击指数、基础防御指数、主动技能等级、被动技能等级、是否死亡、技能加成、属于哪个队伍与他的编号、拥有的武器、受到的 debuff。
- 队伍：名字、包含的角色、初始角色总数、活着的角色数量、上一次行动的玩家、防御加成与攻击加成、还可以加上计算防御加成和攻击加成的函数。

其实，Average 种族的主动技能施加的减体力值（全文的 debuff 含义均为此）也可以记录，其包含结束时间与减的程度。

对于上述信息，我们可以开结构体进行存储。

```c++
struct Weapon{
	char Type;
	double CommonAttack;
};
struct AverageDebuff{
	int RemainTime;
	double multiply;
};
struct Player{
	string Race;
	int Type;
	int Level;
	int belong,pID;
	int HP,maxHP;
	double BasicAttack;
	double BasicDefense;
	int InitiativeSkillLevel;
	int PassiveSkillLevel;
	double SkillBoost;
	bool die;
	Weapon weapon;
	AverageDebuff debuff;
};
struct Team{
	string name;
	Player player[7];
	int live,all;
	double DefenseBoost;
	double AttackBoost;
	inline void RecalculateBoost()
	{
		double def=1.0,atk=1.0;
		for(int i=1;i<=all;i++)
		{
			Player P=player[i];
			if(P.die)
				continue;
			if(P.Race=="Average")
				def+=AveragePassiveBoostLevel[P.PassiveSkillLevel];
			if(P.Race=="Strong")
				atk+=StrongPassiveBoostLevel[P.PassiveSkillLevel];
		}
		def=min(def,1.1),atk=min(atk,1.1);
		DefenseBoost=def;
		AttackBoost=atk;
	}
	int lastPlayer;
	inline bool Live(int id)
	{
		return id<=all&&!player[id].die;
	}
}
```
### 常量
站位与编号、各种族主动技能与被动技能的百分比、种族克制加成与方位加成，还有控制精度的 $\epsilon$。

对于这些常量，我们用 `const` 直接定义。

```c++
const double eps=1e-9;
const double WeakInitiativeBoostLevel[6]={0.00,0.10,0.12,0.15,0.17,0.20};
const double AverageInitiativeBoostLevel[6]={0.00,0.06,0.07,0.08,0.09,0.10};
const double StrongInitiativeBoostLevel[6]={0.00,2.1,2.17,2.24,2.32,2.4};
const double WeakPassiveBoostLevel[6]={0.00,0.013,0.016,0.019,0.022,0.025};
const double AveragePassiveBoostLevel[6]={0.00,0.01,0.02,0.03,0.04,0.05};
const double StrongPassiveBoostLevel[6]={0.00,0.01,0.02,0.03,0.04,0.05};
const double RaceBoostForm[3][3]={
	{1.0,0.9,1.1},
	{1.1,1.0,0.9},
	{0.9,1.1,1.0}
};
const double OrientationBoostForm[6]={1.25,1.00,0.75,0.00,0.75,1.00};
const int TeamPosition[7]={0,5,3,1,2,4,6};
const int MemberPosition[7]={0,3,4,2,5,1,6};
```

### 其余函数
将我们所需要执行的不同操作用函数来编写，可以降低调试的难度。

首先，计算伤害（减体力值）在整个游戏中基本处于核心部分，伤害有三个部分：攻击强度、防御指数、最终造成的伤害。

对于最终造成的伤害，如果传参，除了两名玩家以外，还有方位差与伤害倍率，这个倍率在特殊攻击的武器 `G` 与武器 `M` 中有体现，注意死亡之后要清空与重新计算的东西。

```c++
inline double AttackStrength(double BasicAttack,double AttackBoost,double SkillBoost,double RaceBoost,double OrientationBoost)
{
	return BasicAttack*AttackBoost*SkillBoost*RaceBoost*OrientationBoost;
}
inline double DefenseStrength(double BasicDefense,double DefenseBoost)
{
	return BasicDefense*DefenseBoost;
}
inline void Deduct(Player &P,int more)
{
	P.HP-=more;
	if(P.HP<=0)
	{
		P.HP=0;
		P.die=true;
		team[P.belong].RecalculateBoost();
		team[P.belong].live--;
		P.debuff.RemainTime=0;
	}
}
inline void DeductHP(Player &P1,Player &P2,double r,int diff)
{
	double x=AttackStrength(P1.BasicAttack*P1.weapon.CommonAttack*r,team[P1.belong].AttackBoost,P1.SkillBoost,RaceBoostForm[P1.Type][P2.Type],OrientationBoostForm[diff]);
	double y=DefenseStrength(P2.BasicDefense,team[P2.belong].DefenseBoost);
	int damage=x/y+eps;
	Deduct(P2,damage);
	printf("%s %d took %d damage from %s %d -> %d/%d\n",team[P2.belong].name.c_str(),P2.pID,damage,team[P1.belong].name.c_str(),P1.pID,P2.HP,P2.maxHP);
}
```

与伤害对应的， `Weak` 的技能是回体力，所以我们还可以类似地编写治疗函数：

```c++
inline void Recover(Player &P,int more)
{
	P.HP=min(P.HP+more,P.maxHP);
}
```

其余的，我们按照攻击方式分类编写：

基础攻击就直接按照题面来就可以。

```c++
inline void ClearSkillBoost(Player &P)
{
	P.SkillBoost=1.00;
}
inline void BasicAttack(int TeamID,int PlayerID)
{
	int ID,atkpos,ddgpos;
	scanf(" target=%d atkpos=%d ddgpos=%d",&ID,&atkpos,&ddgpos);
	int diff=(atkpos-ddgpos+6)%6;
	Player &P1=team[TeamID].player[PlayerID];
	Player &P2=team[TeamID^1].player[ID];
	DeductHP(P1,P2,1.00,diff);
	ClearSkillBoost(P1);
}
```

接下来是特殊攻击，特殊攻击中我们可能需要找目标东西两侧的存活队员各一名，先前的 `TeamPosition` 数组就可以使用（这里采用 lambda 编写）。

```c++
inline void SpecialAttack(int TeamID,int PlayerID)
{
	int ID,atkpos,ddgpos;
	scanf(" target=%d atkpos=%d ddgpos=%d",&ID,&atkpos,&ddgpos);
	Player &P1=team[TeamID].player[PlayerID];
	int diff=(atkpos-ddgpos+6)%6;
	
	auto WeaponB=[&]()->void
	{
		Player &P2=team[TeamID^1].player[ID];
		DeductHP(P1,P2,1.25,diff);
	};
	auto WeaponG=[&]()->void
	{
		int now=MemberPosition[ID],p=0,q=0;
		for(int i=now-1;i>=1;i--)
			if(team[TeamID^1].Live(TeamPosition[i]))
			{
				p=TeamPosition[i];
				break;
			}
		for(int i=now+1;i<=6;i++)
			if(team[TeamID^1].Live(TeamPosition[i]))
			{
				q=TeamPosition[i];
				break;
			}
		int all=1+(bool)(p)+(bool)(q);
		double r=1.35/all;
		
		Player &TargetPlayer=team[TeamID^1].player[ID];
		DeductHP(P1,TargetPlayer,r,diff);
		if(p)
		{
			Player &WestPlayer=team[TeamID^1].player[p];
			DeductHP(P1,WestPlayer,r,diff);
		}
		if(q)
		{
			Player &EastPlayer=team[TeamID^1].player[q];
			DeductHP(P1,EastPlayer,r,diff);
		}
	};
	auto WeaponM=[&]()->void
	{
		int now=MemberPosition[ID],p=0,q=0;
		for(int i=now-1;i>=1;i--)
			if(team[TeamID^1].Live(TeamPosition[i]))
			{
				p=TeamPosition[i];
				break;
			}
		for(int i=now+1;i<=6;i++)
			if(team[TeamID^1].Live(TeamPosition[i]))
			{
				q=TeamPosition[i];
				break;
			}
		
		Player &TargetPlayer=team[TeamID^1].player[ID];
		DeductHP(P1,TargetPlayer,1.15,diff);
		if(p)
		{
			Player &WestPlayer=team[TeamID^1].player[p];
			DeductHP(P1,WestPlayer,0.23,diff);
		}
		if(q)
		{
			Player &EastPlayer=team[TeamID^1].player[q];
			DeductHP(P1,EastPlayer,0.23,diff);
		}
	};
	
	if(P1.weapon.Type=='B')
		WeaponB();
	else if(P1.weapon.Type=='G')
		WeaponG();
	else
		WeaponM();
	
	ClearSkillBoost(P1);
}
```

最后就是技能部分，每个种族都考虑一下就行。

```c++
inline void WeakInitiative(Player &P1,Player &P2)
{
	double boost=WeakInitiativeBoostLevel[P1.InitiativeSkillLevel];
	int more=P2.maxHP*boost;
	if(P2.HP==P2.maxHP)
		return;
	Recover(P2,more);
	printf("%s %d recovered +%d hp -> %d/%d\n",team[P2.belong].name.c_str(),P2.pID,more,P2.HP,P2.maxHP);
}
inline void AverageInitiative(Player &P1,Player &P2)
{
	P2.debuff.RemainTime=3;
	P2.debuff.multiply=AverageInitiativeBoostLevel[P1.InitiativeSkillLevel];
}
inline void StrongInitiative(Player &P1,Player &P2)
{
	P2.SkillBoost=StrongInitiativeBoostLevel[P1.InitiativeSkillLevel];
}
inline void useSkill(int TeamID,int PlayerID)
{
	Player &P=team[TeamID].player[PlayerID];
	int ID;
	scanf(" target=%d",&ID);
	if(P.Race=="Average")
	{
		printf("%s %d applied %s skill to %s %d\n",team[TeamID].name.c_str(),PlayerID,P.Race.c_str(),team[TeamID^1].name.c_str(),ID);
		AverageInitiative(P,team[TeamID^1].player[ID]);
	}
	else
	{
		printf("%s %d applied %s skill to %s %d\n",team[TeamID].name.c_str(),PlayerID,P.Race.c_str(),team[TeamID].name.c_str(),ID);
		if(P.Race=="Weak")
			WeakInitiative(P,team[TeamID].player[ID]);
		else
			StrongInitiative(P,team[TeamID].player[ID]);
	}
}
```

最后，我们还剩下 Weak 种族的被动技能、Average 种族带来的 debuff 结算，选择行动的角色、血量公示，找赢家：

```c++
inline void WeakPassive(int TeamID)
{
	double boost=0;
	int member=0;
	for(int i=1;i<=team[TeamID].all;i++)
	{
		Player P=team[TeamID].player[i];
		if(!P.die&&P.Race=="Weak"&&P.PassiveSkillLevel)
		{
			boost+=WeakPassiveBoostLevel[P.PassiveSkillLevel];
			member++;
		}
	}
	if(!member)
		return;
	boost=min(boost,0.05);
	for(int i=1;i<=team[TeamID].all;i++)
	{
		Player &P=team[TeamID].player[i];
		if(P.die)
			continue;
		if(P.HP==P.maxHP)
			continue;
		int more=P.maxHP*boost;
		Recover(P,more);
		printf("%s %d recovered +%d hp -> %d/%d\n",team[TeamID].name.c_str(),i,more,P.HP,P.maxHP);
	}
}
inline int ChoosePlayer(int TeamID)
{
	int PlayerID=0;
	for(int i=team[TeamID].lastPlayer+1;i<=team[TeamID].all;i++)
		if(!team[TeamID].player[i].die)
		{
			PlayerID=i;
			team[TeamID].lastPlayer=PlayerID;
			return PlayerID;
		}
	for(int i=1;i<=team[TeamID].lastPlayer;i++)
		if(!team[TeamID].player[i].die)
		{
			PlayerID=i;
			team[TeamID].lastPlayer=PlayerID;
			return PlayerID;
		}
	return -1;
}
inline void DebuffClearing(int TeamID)
{
	for(int i=1;i<=team[TeamID].all;i++)
	{
		Player &P=team[TeamID].player[i];
		if(P.debuff.RemainTime)
		{
			int more=P.maxHP*P.debuff.multiply;
			P.debuff.RemainTime--;
			Deduct(P,more);
			printf("%s %d took %d damage from skill -> %d/%d\n",team[TeamID].name.c_str(),i,more,P.HP,P.maxHP);
		}
	}
}
inline void ShowHP(int TeamID)
{
	printf("%s: ",team[TeamID].name.c_str());
	for(int i=1;i<=6;i++)
		if(TeamPosition[i]<=team[TeamID].all)
		{
			Player P=team[TeamID].player[TeamPosition[i]];
			printf("%d/%d ",P.HP,P.maxHP);
		}
	puts("");
}
inline void checkWinner()
{
	for(int i=0;i<2;i++)
		if(!team[i].live)
		{
			printf("Team %s won.\n",team[i^1].name.c_str());
			return;
		}
}
```

注意没有 Weak 种族的时候不要结算被动技能。

于是每一轮，我们就可以写成：

```c++
inline void Run(int TeamID)
{
	WeakPassive(TeamID);
	int ID=ChoosePlayer(TeamID);
	string typ;
	cin>>typ;
	if(typ=="Skill")
		useSkill(TeamID,ID);
	else if(typ=="Basicattack")
		BasicAttack(TeamID,ID);
	else
		SpecialAttack(TeamID,ID);
	DebuffClearing(TeamID^1);
	ShowHP(1);ShowHP(0);
	puts("");
}
```

读入部分与初始化部分略去，代码详情见[此](https://www.luogu.com.cn/paste/o37zcxzx)。

本篇代码中，将种族与数字进行映射，同时将队伍编号为 $0/1$，以降低编写难度。
