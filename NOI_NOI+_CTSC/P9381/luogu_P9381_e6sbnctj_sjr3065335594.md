大概是人生中第四道大模拟？

这道题相对于猪国杀来说在思路上简单很多，但代码相对长一些。

# P9381 那些脑海里最珍贵的 题解

作为一道大模拟，题干必定是非常的长，所以在开始写题之前，必须把整个题面全部读明白，而且要找到这题的模拟难点（比如猪国杀的无懈可击，但这道题貌似没有什么难点），这样可以在写代码的时候注意去迎合难点，让难点的操作更方便，降低一点难度。

当然，代码中的变量名一定要合理，不然可能会出现写着写着不知道自己在干什么的情况。

接下来我来分模块说一下这道题究竟该怎么写。

## 定义

有了一个完整的、好的定义就是做好大模拟的第一步，如果你的定义写的很繁琐，那么代码一定会很难写。

经过读题，我们可以注意到，对于每一个人，要存储的信息有：

1. 种族 `Type`。

2. 等级 `Lv` （不必要）。

3. 最大血量 `maxhp`，攻击力 `atk`，防御力 `def`。

4. 主动技能等级 `skillLv`，被动技能等级 `passivesklLv`。

5. 武器类型 `weapontype`，武器攻击路 `weaponatk`。

6. 战斗中的血量 `hp`。

7. 技能加成 `delskl`（Strong 的主动技能）。

8. 受到的负面效果 `debuff` 和持续回合数 `turn`（Average 的主动技能）。

所以我们直接开一个结构体 `Role` 存储每一个人的信息。

```cpp
struct Role {
	int Type,weapontype,Lv,maxhp;
	double atk,def,weaponatk;
	int skillLv,passivesklLv;
	int hp;
	double delskl;
	double debuff;int turn;
	void print() {
		puts("-----------");
		/*
        可以在这里加入你的调试内容
        */
		puts("-----------");
	}
}team[10][2];
```

这里结构体类型 `team` 开了二维数组，可以方便的使用南队或者是北队。

由于回合数对 $2$ 取模的结果为 $1$ 时是南队行动，所以我们让 $1$ 这一维表示南队，$0$ 这一维表示北队。

由于游戏中还会有全队的攻击力加成和防御力加成，所以再开两个数组。

```cpp
double delatk[2]={1,1},deldef[2]={1,1};
```

各种技能的属性也存一下方便调用。

```cpp
double WP[]={0,0.013,0.016,0.019,0.022,0.025};
double AP[]={0,0.01,0.02,0.03,0.04,0.05};
double SP[]={0,0.01,0.02,0.03,0.04,0.05};
double WS[]={0,0.1,0.12,0.15,0.17,0.2};
double AS[]={0,0.06,0.07,0.08,0.09,0.1};
double SS[]={0,2.1,2.17,2.24,2.32,2.4};
double WP2[2];
double Race[4][4]={
{0,0,0,0},
{0,1,0.9,1.1},
{0,1.1,1,0.9},
{0,0.9,1.1,1}
};
double dir[]={1.25,1,0.75,0,0.75,1};
```

`WP2` 存储 Weak 被动技能的回血百分比。 

注意初始值为 $1$。

## 输入

这题的输入主要是考察对字符串的理解。

为了方便，我们先将各个种族名称和武器名称对应成数字。

```cpp
map<string,int>mT1,mW1;
void init() {
	mT1["Weak"]=1,mT1["Average"]=2,mT1["Strong"]=3;
	mW1["B"]=1,mW1["G"]=2,mW1["M"]=3;
}
```

然后就是字符串处理部分了，只需要熟练掌握 `substr` 的用法就可以了。

首先写两个将数字字符串转换为整数和浮点数的函数，来读取科学计数法的数。

```cpp
int to_int(string str) {
	int len=str.size();int val=0,f=1;
	for(int i=0;i<len;i++) {
		if(str[i]=='-')f=-1;
		else val=val*10+str[i]-'0';
	}
	return val*f;
}
int p10[]={1,10,100,1000,10000,100000,1000000,10000000};
double to_double(string str) {
	int len=str.size();int val=0;
	for(int i=0;i<len;i++) {
		if(str[i]=='e') {
			int x=to_int(str.substr(i+1));
			return 1.0*val/p10[-x];
		}
		val=val*10+str[i]-'0';
	}
	return 0;
}
```

可以看到这样的调用是很巧妙的，可以省掉不少代码。

然后就是读入每个角色的信息。

```cpp
void input(int tt,int id) {
	string Te,Lv,Hp,Atk,Def,Skill,Pass,Wea,WAtk;
	team[id][tt].delskl=1;
	cin>>Te>>Lv>>Hp>>Atk>>Def>>Skill>>Pass>>Wea>>WAtk;
	team[id][tt].Type=mT1[Te];
	team[id][tt].Lv=to_int(Lv.substr(3));
	team[id][tt].maxhp=team[id][tt].hp=to_int(Hp.substr(6));
	team[id][tt].atk=to_double(Atk.substr(4));
	team[id][tt].def=to_double(Def.substr(4));
	team[id][tt].skillLv=to_int(Skill.substr(8));
	team[id][tt].passivesklLv=to_int(Pass.substr(13));
	team[id][tt].weapontype=mW1[Wea];
	team[id][tt].weaponatk=to_double(WAtk.substr(10));
}
```

比较长但是还是比较好懂的，注意每一个取子串的位置和类型的转换。

每个回合里的读入类似，不再赘述。

## 找到出手的角色

由于输入并没有给我们是谁在这一回合出手，所以需要自己求一下。

```cpp
int getplayer(int tim,int las) {//tim 是当前回合数%2，即哪一队出手，las是本队上一次出手的人
	for(int i=las+1;i<=n[tim];i++)
		if(team[i][tim].hp>0)
			return i;
	for(int i=1;i<=las;i++)	
		if(team[i][tim].hp>0)
			return i;
	return 0;
}
```

## 被动技能

这一部分比较好写，只要把对应的属性值加到对应的数组上就行。

```cpp
void PASSIVESKL(int tt,int pl,int kk) {//以后的代码中 pl 代表技能或攻击发动者，tt 为 pl 的队伍
	int ty=team[pl][tt].Type,lv=team[pl][tt].passivesklLv;
	if(ty==1) {
		WP2[tt]+=kk*WP[lv];
	} else if(ty==2) {
		deldef[tt]+=kk*AP[lv];
	} else {
		delatk[tt]+=kk*SP[lv];
	}
}
```

这里加一个系数，可以在减回去而不用额外写一个函数。

## 处理死亡

一个角色死掉之后需要清掉其被动技能和负面效果。

```cpp
void deal_death(int pl,int tt) {
	PASSIVESKL(tt,pl,-1);
	team[pl][tt].turn=0;
}
```

## 回复生命值

注意回复量是否为 $0$ 和是否已经是满血即可。

```cpp
void Heal(int tt,int pl,int x) {
	if(team[pl][tt].hp<=0||x==0)return;
	if(team[pl][tt].hp==team[pl][tt].maxhp)return;
	if(tt==1)printf("South ");
	else printf("North ");
	team[pl][tt].hp=min(team[pl][tt].maxhp,team[pl][tt].hp+x);
	printf("%d recovered +%d hp -> %d/%d\n",pl,x,team[pl][tt].hp,team[pl][tt].maxhp);
}
```

输出不要少加或者多加空格。

## 造成伤害

直接照着题目里给的式子写就行了。

```cpp
void Attack(int tt,int pl,int tar,int ap,int dp,double base) {
	double x=base*team[pl][tt].delskl*min(1.1,delatk[tt])*Race[team[pl][tt].Type][team[tar][1-tt].Type]*dir[(abs(ap-dp)%6)];
	LL damage=(LL)(x/(min(1.1,deldef[1-tt])*team[tar][1-tt].def));
	if(tt)printf("North %d took %lld damage from South %d -> ",tar,damage,pl);
	else printf("South %d took %lld damage from North %d -> ",tar,damage,pl);
	team[tar][1-tt].hp=max(0ll,team[tar][1-tt].hp-damage);
	printf("%d/%d\n",team[tar][1-tt].hp,team[tar][1-tt].maxhp);
	if(team[tar][1-tt].hp<=0)deal_death(tar,1-tt);
}
```

## 普通攻击

为了方便直接把攻击方位和防守方位写到这里了。不要写错基础攻击强度。

```cpp
void BASICATTACK(int tt,int pl,int tar) {
	string Ap,Dp;
	cin>>Ap>>Dp;
	int atkpos=to_int(Ap.substr(7)),ddgpos=to_int(Dp.substr(7));
	Attack(tt,pl,tar,atkpos,ddgpos,1.0*team[pl][tt].atk*team[pl][tt].weaponatk);
}
```

## 特殊攻击

这一部分稍微麻烦一点，不过我们在写造成伤害的 `Attack()` 函数的时候已经判断了死亡，可以大大减少代码复杂度。

```cpp
int getpos(int id,int tt) {//求一下这个人所在的位置
	for(int i=1;i<=n[tt];i++)
		if(num[n[tt]][i]==id)return i;
	return -1;
}

void SPECIALATTACK(int tt,int pl,int tar) {
	string Ap,Dp;
	cin>>Ap>>Dp;
	int atkpos=to_int(Ap.substr(7)),ddgpos=to_int(Dp.substr(7));
	if(team[pl][tt].weapontype==1) {
		Attack(tt,pl,tar,atkpos,ddgpos,1.25*team[pl][tt].atk*team[pl][tt].weaponatk);
	} else if(team[pl][tt].weapontype==2) {
		int pos=getpos(tar,1-tt),Pl=-1,Pr=-1,x=3;
		for(int i=1;i<pos;i++)if(team[num[n[1-tt]][i]][1-tt].hp>0)Pl=num[n[1-tt]][i];
		for(int i=n[1-tt];i>pos;i--)if(team[num[n[1-tt]][i]][1-tt].hp>0)Pr=num[n[1-tt]][i];
		if(Pl==-1)x--;if(Pr==-1)x--;
		Attack(tt,pl,tar,atkpos,ddgpos,1.35/x*team[pl][tt].atk*team[pl][tt].weaponatk);
		if(Pl!=-1)Attack(tt,pl,Pl,atkpos,ddgpos,1.35/x*team[pl][tt].atk*team[pl][tt].weaponatk);
		if(Pr!=-1)Attack(tt,pl,Pr,atkpos,ddgpos,1.35/x*team[pl][tt].atk*team[pl][tt].weaponatk);
	} else {
		int pos=getpos(tar,1-tt),Pl=-1,Pr=-1;
		for(int i=1;i<pos;i++)if(team[num[n[1-tt]][i]][1-tt].hp>0)Pl=num[n[1-tt]][i];
		for(int i=n[1-tt];i>pos;i--)if(team[num[n[1-tt]][i]][1-tt].hp>0)Pr=num[n[1-tt]][i];
		Attack(tt,pl,tar,atkpos,ddgpos,1.15*team[pl][tt].atk*team[pl][tt].weaponatk);
		if(Pl!=-1)Attack(tt,pl,Pl,atkpos,ddgpos,0.23*team[pl][tt].atk*team[pl][tt].weaponatk);
		if(Pr!=-1)Attack(tt,pl,Pr,atkpos,ddgpos,0.23*team[pl][tt].atk*team[pl][tt].weaponatk);
	}
}
```

后边这两个比较大的部分主要是在找左边和右边的人是谁，如果用的是链表就可以规避掉这个问题，不过感觉这样写更好理解一些。

感觉重合度比较高？写个函数试试！

## 主动技能

这部分可以说是很麻烦了，当然麻烦的主要是 `Average` 的“流血”效果，先把简单的框架写出来，最后补一下流血效果。

```cpp
void SKILL(int tt,int pl,int tar) {
	int ty=team[pl][tt].Type,lv=team[pl][tt].skillLv;
	if(ty==1) {
		if(tt)printf("South %d applied Weak skill to South %d\n",pl,tar);
		else printf("North %d applied Weak skill to North %d\n",pl,tar);
		Heal(tt,tar,WS[lv]*team[tar][tt].maxhp);
	} else if(ty==2) {
		team[tar][1-tt].debuff=AS[lv];
		team[tar][1-tt].turn=3;
		if(tt)printf("South %d applied Average skill to North %d\n",pl,tar);
		else printf("North %d applied Average skill to South %d\n",pl,tar);
	} else {
		team[tar][tt].delskl=SS[lv];
		if(tt)printf("South %d applied Strong skill to South %d\n",pl,tar);
		else printf("North %d applied Strong skill to North %d\n",pl,tar);
	}
}
```

中间的部分上完了 debuff，我们只要在写一个函数给每个人结算即可。

```cpp
void debuff(int pl,int tt) {
	if(team[pl][tt].turn==0)return;
	if(tt)printf("South ");
	else printf("North ");
	team[pl][tt].turn--;
	int damage=(int)team[pl][tt].maxhp*team[pl][tt].debuff;
	team[pl][tt].hp=max(0,team[pl][tt].hp-damage);
	printf("%d took %d damage from skill -> %d/%d\n",pl,damage,team[pl][tt].hp,team[pl][tt].maxhp);
	if(team[pl][tt].hp<=0)deal_death(pl,tt);
}
```

注意结算的时间是**对方回合结束的时候**，而且要编号**从小到大**一次结算。

还要注意的是效果的覆盖，即使技能等级比原来更低也会覆盖掉。

## 输出局面

直接输出，注意先输出北再输出南，而且是按从西到东而非编号顺序。

```cpp
void print() {
	printf("North: ");
	for(int i=1;i<=n[0];i++)
		printf("%d/%d ",team[num[n[0]][i]][0].hp,team[num[n[0]][i]][0].maxhp);
	printf("\nSouth: ");
	for(int i=1;i<=n[1];i++)
		printf("%d/%d ",team[num[n[1]][i]][1].hp,team[num[n[1]][i]][1].maxhp);
	printf("\n\n");
}
```

## 判断胜负

判断哪一方的所有角色血量都为 $0$ 即可。

```cpp
void CHECKWIN() {
	bool flg1=0,flg0=0;
	for(int i=1;i<=n[1];i++)
		if(team[i][1].hp>0)flg1=1;
	for(int i=1;i<=n[0];i++)
		if(team[i][0].hp>0)flg0=1;
	if(!flg0)printf("Team South won.\n"),exit(0);
	if(!flg1)printf("Team North won.\n"),exit(0);
}
```

## 主程序

第一部分：输入+预处理。

```cpp
cin>>n[1]>>n[0];
init();
for(int i=1;i<=n[1];i++)input(1,i),PASSIVESKL(1,i,1);//开始的时候要把被动都触发一下！
for(int i=1;i<=n[0];i++)input(0,i),PASSIVESKL(0,i,1);
cin>>T;
int las[2]={100,100};//记录每一队上次出手的人
```

第二部分：回合内部。

```cpp
for(int tim=1;tim<=T;tim++) {
    int tt=tim%2;int now=getplayer(tt,las[tt]);
    las[tt]=now;
    string Ty,Tar,Ap,Dp;
    cin>>Ty>>Tar;
    int target=to_int(Tar.substr(7));
    for(int i=1;i<=n[tt];i++)
        Heal(tt,i,min(0.05,WP2[tt])*team[i][tt].maxhp);//结算Weak的被动
    if(Ty=="Basicattack") {
        BASICATTACK(tt,now,target);
        team[now][tt].delskl=1;//每次攻击之后一定要清空
    } else if(Ty=="Specialattack") {
        SPECIALATTACK(tt,now,target);
        team[now][tt].delskl=1;
    } else {
        SKILL(tt,now,target);
    }
    for(int i=1;i<=n[1-tt];i++)debuff(i,1-tt);//结算对方的debuff
    print();
}
```

第三部分：胜负判断。

```cpp
CHECKWIN();
```

到这里整个代码也就写完了。

# 完整代码

```cpp
#include<bits/stdc++.h>
#define LL long long
#define mkp(x,y) make_pair(x,y)
#define CLR(a,x) memset(a,x,sizeof(a))
//#define int long long
//#define int __int128
using namespace std;
const int N = 2e5 + 5;
const int M = 1e6 + 5;
const int I_INF = 2e9 + 5;
const LL LL_INF = 2e18 + 5;


namespace sjr3065335594 {

struct Role {
	int Type,weapontype,Lv,maxhp;
	double atk,def,weaponatk;
	int skillLv,passivesklLv;
	int hp;
	double delskl;
	double debuff;int turn;
	void print() {
		puts("-----------");
		printf("Type:%d\nweapontype:%d\nLv:%d\nmaxhp%d\n",Type,weapontype,Lv,maxhp);
		printf("atk:%.6lf def:%.6lf\n",atk,def);
		printf("skillLv:%d\npassivesklLv:%d\nweaponatk:%d\n",skillLv,passivesklLv,weaponatk);
		puts("-----------");
	}
}team[10][2];
double delatk[2]={1,1},deldef[2]={1,1};
map<string,int>mT1,mW1;
void init() {
	mT1["Weak"]=1,mT1["Average"]=2,mT1["Strong"]=3;
	mW1["B"]=1,mW1["G"]=2,mW1["M"]=3;
}

int to_int(string str) {
	int len=str.size();int val=0,f=1;
	for(int i=0;i<len;i++) {
		if(str[i]=='-')f=-1;
		else val=val*10+str[i]-'0';
	}
	return val*f;
}
int p10[]={1,10,100,1000,10000,100000,1000000,10000000};
double to_double(string str) {
	int len=str.size();int val=0;
	for(int i=0;i<len;i++) {
		if(str[i]=='e') {
			int x=to_int(str.substr(i+1));
			return 1.0*val/p10[-x];
		}
		val=val*10+str[i]-'0';
	}
	return 0;
}

int num[7][7]={
{0,0,0,0,0,0,0},
{0,1,0,0,0,0,0},
{0,1,2,0,0,0,0},
{0,3,1,2,0,0,0},
{0,3,1,2,4,0,0},
{0,5,3,1,2,4,0},
{0,5,3,1,2,4,6}
};
double WP[]={0,0.013,0.016,0.019,0.022,0.025};
double AP[]={0,0.01,0.02,0.03,0.04,0.05};
double SP[]={0,0.01,0.02,0.03,0.04,0.05};
double WS[]={0,0.1,0.12,0.15,0.17,0.2};
double AS[]={0,0.06,0.07,0.08,0.09,0.1};
double SS[]={0,2.1,2.17,2.24,2.32,2.4};
double WP2[2];
double Race[4][4]={
{0,0,0,0},
{0,1,0.9,1.1},
{0,1.1,1,0.9},
{0,0.9,1.1,1}
};
double dir[]={1.25,1,0.75,0,0.75,1};
int n[2],T;

void CHECKWIN() {
	bool flg1=0,flg0=0;
	for(int i=1;i<=n[1];i++)
		if(team[i][1].hp>0)flg1=1;
	for(int i=1;i<=n[0];i++)
		if(team[i][0].hp>0)flg0=1;
	if(!flg0)printf("Team South won.\n"),exit(0);
	if(!flg1)printf("Team North won.\n"),exit(0);
}
int getplayer(int tim,int las) {
	for(int i=las+1;i<=n[tim];i++)
		if(team[i][tim].hp>0)
			return i;
	for(int i=1;i<=las;i++)	
		if(team[i][tim].hp>0)
			return i;
	return 0;
}

void input(int tt,int id) {
	string Te,Lv,Hp,Atk,Def,Skill,Pass,Wea,WAtk;
	team[id][tt].delskl=1;
	cin>>Te>>Lv>>Hp>>Atk>>Def>>Skill>>Pass>>Wea>>WAtk;
	team[id][tt].Type=mT1[Te];
	team[id][tt].Lv=to_int(Lv.substr(3));
	team[id][tt].maxhp=team[id][tt].hp=to_int(Hp.substr(6));
	team[id][tt].atk=to_double(Atk.substr(4));
	team[id][tt].def=to_double(Def.substr(4));
	team[id][tt].skillLv=to_int(Skill.substr(8));
	team[id][tt].passivesklLv=to_int(Pass.substr(13));
	team[id][tt].weapontype=mW1[Wea];
	team[id][tt].weaponatk=to_double(WAtk.substr(10));
}

void Heal(int tt,int pl,int x) {
	if(team[pl][tt].hp<=0||x==0)return;
	if(team[pl][tt].hp==team[pl][tt].maxhp)return;
	if(tt==1)printf("South ");
	else printf("North ");
	team[pl][tt].hp=min(team[pl][tt].maxhp,team[pl][tt].hp+x);
	printf("%d recovered +%d hp -> %d/%d\n",pl,x,team[pl][tt].hp,team[pl][tt].maxhp);
}

void PASSIVESKL(int tt,int pl,int kk) {
	int ty=team[pl][tt].Type,lv=team[pl][tt].passivesklLv;
	if(ty==1) {
		WP2[tt]+=kk*WP[lv];
	} else if(ty==2) {
		deldef[tt]+=kk*AP[lv];
	} else {
		delatk[tt]+=kk*SP[lv];
	}
}

void SKILL(int tt,int pl,int tar) {
	int ty=team[pl][tt].Type,lv=team[pl][tt].skillLv;
	if(ty==1) {
		if(tt)printf("South %d applied Weak skill to South %d\n",pl,tar);
		else printf("North %d applied Weak skill to North %d\n",pl,tar);
		Heal(tt,tar,WS[lv]*team[tar][tt].maxhp);
	} else if(ty==2) {
		team[tar][1-tt].debuff=AS[lv];
		team[tar][1-tt].turn=3;
		if(tt)printf("South %d applied Average skill to North %d\n",pl,tar);
		else printf("North %d applied Average skill to South %d\n",pl,tar);
	} else {
		team[tar][tt].delskl=SS[lv];
		if(tt)printf("South %d applied Strong skill to South %d\n",pl,tar);
		else printf("North %d applied Strong skill to North %d\n",pl,tar);
	}
}

void deal_death(int pl,int tt) {
	PASSIVESKL(tt,pl,-1);
	team[pl][tt].turn=0;
}

int getpos(int id,int tt) {
	for(int i=1;i<=n[tt];i++)
		if(num[n[tt]][i]==id)return i;
	return -1;
}

void Attack(int tt,int pl,int tar,int ap,int dp,double base) {
	double x=base*team[pl][tt].delskl*min(1.1,delatk[tt])*Race[team[pl][tt].Type][team[tar][1-tt].Type]*dir[(abs(ap-dp)%6)];
	LL damage=(LL)(x/(min(1.1,deldef[1-tt])*team[tar][1-tt].def));
	if(tt)printf("North %d took %lld damage from South %d -> ",tar,damage,pl);
	else printf("South %d took %lld damage from North %d -> ",tar,damage,pl);
	team[tar][1-tt].hp=max(0ll,team[tar][1-tt].hp-damage);
	printf("%d/%d\n",team[tar][1-tt].hp,team[tar][1-tt].maxhp);
	if(team[tar][1-tt].hp<=0)deal_death(tar,1-tt);
}

void debuff(int pl,int tt) {
	if(team[pl][tt].turn==0)return;
	if(tt)printf("South ");
	else printf("North ");
	team[pl][tt].turn--;
	int damage=(int)team[pl][tt].maxhp*team[pl][tt].debuff;
	team[pl][tt].hp=max(0,team[pl][tt].hp-damage);
	printf("%d took %d damage from skill -> %d/%d\n",pl,damage,team[pl][tt].hp,team[pl][tt].maxhp);
	if(team[pl][tt].hp<=0)deal_death(pl,tt);
}

void BASICATTACK(int tt,int pl,int tar) {
	string Ap,Dp;
	cin>>Ap>>Dp;
	int atkpos=to_int(Ap.substr(7)),ddgpos=to_int(Dp.substr(7));
	Attack(tt,pl,tar,atkpos,ddgpos,1.0*team[pl][tt].atk*team[pl][tt].weaponatk);
}

void SPECIALATTACK(int tt,int pl,int tar) {
	string Ap,Dp;
	cin>>Ap>>Dp;
	int atkpos=to_int(Ap.substr(7)),ddgpos=to_int(Dp.substr(7));
	if(team[pl][tt].weapontype==1) {
		Attack(tt,pl,tar,atkpos,ddgpos,1.25*team[pl][tt].atk*team[pl][tt].weaponatk);
	} else if(team[pl][tt].weapontype==2) {
		int pos=getpos(tar,1-tt),Pl=-1,Pr=-1,x=3;
		for(int i=1;i<pos;i++)if(team[num[n[1-tt]][i]][1-tt].hp>0)Pl=num[n[1-tt]][i];
		for(int i=n[1-tt];i>pos;i--)if(team[num[n[1-tt]][i]][1-tt].hp>0)Pr=num[n[1-tt]][i];
		if(Pl==-1)x--;if(Pr==-1)x--;
		Attack(tt,pl,tar,atkpos,ddgpos,1.35/x*team[pl][tt].atk*team[pl][tt].weaponatk);
		if(Pl!=-1)Attack(tt,pl,Pl,atkpos,ddgpos,1.35/x*team[pl][tt].atk*team[pl][tt].weaponatk);
		if(Pr!=-1)Attack(tt,pl,Pr,atkpos,ddgpos,1.35/x*team[pl][tt].atk*team[pl][tt].weaponatk);
	} else {
		int pos=getpos(tar,1-tt),Pl=-1,Pr=-1;
		for(int i=1;i<pos;i++)if(team[num[n[1-tt]][i]][1-tt].hp>0)Pl=num[n[1-tt]][i];
		for(int i=n[1-tt];i>pos;i--)if(team[num[n[1-tt]][i]][1-tt].hp>0)Pr=num[n[1-tt]][i];
		Attack(tt,pl,tar,atkpos,ddgpos,1.15*team[pl][tt].atk*team[pl][tt].weaponatk);
		if(Pl!=-1)Attack(tt,pl,Pl,atkpos,ddgpos,0.23*team[pl][tt].atk*team[pl][tt].weaponatk);
		if(Pr!=-1)Attack(tt,pl,Pr,atkpos,ddgpos,0.23*team[pl][tt].atk*team[pl][tt].weaponatk);
	}
}

void print() {
	printf("North: ");
	for(int i=1;i<=n[0];i++)
		printf("%d/%d ",team[num[n[0]][i]][0].hp,team[num[n[0]][i]][0].maxhp);
	printf("\nSouth: ");
	for(int i=1;i<=n[1];i++)
		printf("%d/%d ",team[num[n[1]][i]][1].hp,team[num[n[1]][i]][1].maxhp);
	printf("\n\n");
}

int main() {
//	ios :: sync_with_stdio(false);
//	cin.tie(0), cout.tie(0);
	cin>>n[1]>>n[0];
	init();
	for(int i=1;i<=n[1];i++)input(1,i),PASSIVESKL(1,i,1);
	for(int i=1;i<=n[0];i++)input(0,i),PASSIVESKL(0,i,1);
	cin>>T;
	int las[2]={100,100};
	for(int tim=1;tim<=T;tim++) {
		int tt=tim%2;int now=getplayer(tt,las[tt]);
		las[tt]=now;
		string Ty,Tar,Ap,Dp;
		cin>>Ty>>Tar;
		int target=to_int(Tar.substr(7));
		for(int i=1;i<=n[tt];i++)
			Heal(tt,i,min(0.05,WP2[tt])*team[i][tt].maxhp);
		if(Ty=="Basicattack") {
			BASICATTACK(tt,now,target);
			team[now][tt].delskl=1;
		} else if(Ty=="Specialattack") {
			SPECIALATTACK(tt,now,target);
			team[now][tt].delskl=1;
		} else {
			SKILL(tt,now,target);
		}
		for(int i=1;i<=n[1-tt];i++)debuff(i,1-tt);
		print();
	}
	CHECKWIN();
	return 0;
}

}

int main() {

	return sjr3065335594 :: main();
}
```
