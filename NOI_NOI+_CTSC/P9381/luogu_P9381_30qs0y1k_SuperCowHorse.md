>纪念我写出的第四道大模拟——那些脑海里最珍贵的
---
### 前言
[题目传送门](https://www.luogu.com.cn/problem/P9381)。

这道题比我做过的[麻将模拟器](https://www.luogu.com.cn/problem/P7147)和[德州消消乐](https://www.luogu.com.cn/problem/P8422)都要简单一点，后两题都需要超级无敌大 dp 去计算某个东西（前者是和牌距离，后者是组合奖分），但这题不用，只需要直接按题意模拟就可以了。

### 初始化
~~搞好初始化是一切大模拟的关键。~~ 先来看看一些变量的作用。

```cpp
struct Peoples{//代表一个人
	string name;int team,id,pos;//种族名称，队伍编号，编号，所处位置
	double atk,def,weaatk,skiatk;//基础攻击指数，基础防御指数，武器攻击力，技能加成
	int maxhp,hp,skilv,paslv,lev,weaty,type;//血量上限，当前血量，主动技能等级，被动技能等级，等级，武器类型，种族类型
	int roundAve;double delAve;//Average 的主动技能
	inline void Debug(){
		cout<<name<<"\n";
	}
};
struct Teams{//代表一个队
	int n,last;string name;//人数，上次行动的人，队伍名称
	Peoples e[10];int pos[10];//角色，每个位置上的角色
	double teamatk,teamdef,teamhp;//队伍攻击加成，队伍防御加成，队伍回血量（其中队伍回血量是 Weak 的被动）
}a[2];
double posatk[6]={1.25,1,0.75,0,0.75,1};//方位加成
double typatk[4][4]={{},{0,1,0.9,1.1},{0,1.1,1.0,0.9},{0,0.9,1.1,1}};//种族加成
double ski[4][6]={{},{0,0.1,0.12,0.15,0.17,0.2},{0,0.06,0.07,0.08,0.09,0.1},{0,2.1,2.17,2.24,2.32,2.4}};//主动技能
double pas[4][6]={{},{0,0.013,0.016,0.019,0.022,0.025},{0,0.01,0.02,0.03,0.04,0.05},{0,0.01,0.02,0.03,0.04,0.05}};//被动技能
```
### 读入
然后是读入。这里我脑子抽掉了，没有想到用 `scanf` 的内置函数直接去输入，而是写了一个又臭又长的 `cin`。

考虑到每一行 `=` 后面都代表着一个数据，这样我们就可以根据 `=` 出现的次数，来读入当前的数据。武器类型 `B`、`G`、`M` 直接特判即可。

~~但还是建议读入这边去看其他用 `scanf` 的题解。~~
```cpp
inline void Input(){
	cin>>a[0].n>>a[1].n;
	a[0].name="South";a[1].name="North";
	string s;getline(cin,s);
	for(int j=0;j<2;++j){
		a[j].teamatk=a[j].teamdef=1;a[j].teamhp=0;
		for(int i=1;i<=a[j].n;++i){
			getline(cin,s);
			if(s[0]=='W'){
				a[j].e[i].name="Weak";
				a[j].e[i].type=1;
			}
			else if(s[0]=='A'){
				a[j].e[i].name="Average";
				a[j].e[i].type=2;
			}
			else if(s[0]=='S'){
				a[j].e[i].name="Strong";
				a[j].e[i].type=3;
			}
			int now,cnt=0;double res=0;
			for(int k=0;k<s.size();++k){//枚举每一个等号
				if(s[k]=='B'||s[k]=='G'||s[k]=='M'){//特判武器
					a[j].e[i].weaty=s[k]=='B'?1:(s[k]=='G'?2:3);
				}
				if(s[k]=='='){
					++cnt;now=0;
					++k;while(s[k]>='0'&&s[k]<='9'){//用类似快读的思想读入每一个数
						now=now*10+s[k]-'0';
						++k;
					}
					if(s[k]=='e'){//浮点数直接用 double 存
						res=now;
						for(int p=1;p<=s[k+2]-'0';++p){
							res/=10.0;
						}
					}
					switch(cnt){//分类讨论是第几个等号
						case 1:a[j].e[i].lev=now;//等级
						case 2:a[j].e[i].maxhp=now;//血量上限
						case 3:a[j].e[i].atk=res;//基础攻击指数
						case 4:a[j].e[i].def=res;//基础防御指数
						case 5:a[j].e[i].skilv=now;//主动技能等级
						case 6:a[j].e[i].paslv=now;//被动技能等级
						case 7:a[j].e[i].weaatk=res;//武器攻击力
					}
				}
			}
			a[j].e[i].hp=a[j].e[i].maxhp;//当前血量
			a[j].e[i].team=j;a[j].e[i].id=i;
			a[j].e[i].skiatk=1;//技能加成初始为 1
		}
	}
	for(int j=0;j<2;++j){//计算每一个人在第几位，即按 531246 的顺序，这个人排在第几位
		int cnt=0;
		for(int i=((a[j].n&1)?a[j].n:a[j].n-1);i>=1;i-=2){//枚举 531
			a[j].e[i].pos=++cnt;
		}
		for(int i=2;i<=a[j].n;i+=2){//枚举 246
			a[j].e[i].pos=++cnt;
		}
		for(int i=1;i<=a[j].n;++i){
			a[j].pos[a[j].e[i].pos]=i;
		}
	}
}
```
### 战斗
和输入一样，我们在战斗时可以通过等号，来输入特定的数值。

一些函数在后文会详细介绍。
``` cpp
inline void R(int Round){
	int t=Round&1;//计算当前是哪一个队伍行动
	int p=a[t].last;
	for(int i=a[t].last+1;;++i){//枚举下一个出场的人
		if(i>a[t].n) i=1;
		if(a[t].e[i].hp>0){
			p=i;
			break;
		}
	}
	a[t].last=p;
	string s;getline(cin,s);
	Passive1();Passive2(t);//更新被动，Passive1 更新队伍攻击加成、队伍防御加成和回血量，Passive2 通过 Weak 的被动技能来回血
	if(s[1]=='k'){
		Skill(t,p,s[13]-'0');//技能
	}
	else{
		int cnt=0,now=0,tar,atk,ddg;
		for(int k=0;k<s.size();++k){//枚举等号
			if(s[k]=='='){
				++cnt;now=0;
				++k;while(s[k]>='0'&&s[k]<='9'){
					now=now*10+s[k]-'0';++k;
				}
				switch(cnt){
					case 1:tar=now;
					case 2:atk=now;
					case 3:ddg=now;
				}
			}
		}
		if(s[0]=='B'){
			BasicAttack(t,p,tar,posatk[((atk-ddg)%6+6)%6]);//普通攻击
		}
		else{
			SpeciAttack(t,p,tar,posatk[((atk-ddg)%6+6)%6]);//特殊攻击
		}
	}
	UpdateAve(t^1);//Average 的主动技能
	Print(1);Print(0);//输出当前血量
	cout<<"\n";
}
inline void Playing(){
	int Q;cin>>Q;
	string s;getline(cin,s);
	for(int Round=0;Round<Q;++Round){
		R(Round);//每一个回合
	}
	Win(0);Win(1);//判断胜负
}
```
### 内置函数
一个一个来吧。

- $\operatorname{Passive1}$
```cpp
inline void Passive1(){
	for(int j=0;j<2;++j){
		double cnt1=0,cnt2=0,cnt3=0;
		a[j].teamatk=a[j].teamdef=1;a[j].teamhp=0;//初始化
		for(int i=1;i<=a[j].n;++i){//判断种族来获得加成
			if(a[j].e[i].type==1&&a[j].e[i].hp>0) cnt1+=pas[1][a[j].e[i].paslv];
			if(a[j].e[i].type==2&&a[j].e[i].hp>0) cnt2+=pas[2][a[j].e[i].paslv];
			if(a[j].e[i].type==3&&a[j].e[i].hp>0) cnt3+=pas[3][a[j].e[i].paslv];
		}
		cnt1=min(cnt1,0.05L);cnt2=min(cnt2,0.1L);cnt3=min(cnt3,0.1L);//计算最终的加成
		a[j].teamatk+=cnt3;a[j].teamdef+=cnt2;a[j].teamhp+=cnt1;
	}
}
```
- $\operatorname{Passive2}$ 和 $\operatorname{UpdateAve}$
```cpp
inline int UpdateHp(int &hp,int maxhp,double delhp){//delhp 是血量变化的比率，为正就是回血，为负就是扣血。这里还需要返回血量的变化量，方便进行输出。（加上 1e-9 的原因是：精度会爆炸）
	if(delhp>0) hp=min(hp+int(floor(delhp*1.0*maxhp+1e-9)),maxhp);
	if(delhp<0) hp=max(hp-int(floor(-delhp*1.0*maxhp+1e-9)),0);
	if(delhp>0) return int(floor(delhp*1.0*maxhp+1e-9));
	if(delhp<0) return int(floor(-delhp*1.0*maxhp+1e-9));
	return -1;
}
inline void Passive2(int T){
	double cnt=0;bool g=0;
	for(int i=1;i<=a[T].n;++i){
		if(a[T].e[i].maxhp==a[T].e[i].hp||a[T].e[i].hp==0) continue;
		int hp=a[T].e[i].hp;
		int del=UpdateHp(a[T].e[i].hp,a[T].e[i].maxhp,a[T].teamhp);//回血
		if(hp!=a[T].e[i].hp) cout<<a[T].name<<' '<<a[T].e[i].id<<" recovered +"<<del<<" hp -> "<<a[T].e[i].hp<<"/"<<a[T].e[i].maxhp<<"\n";//回复量为 0 不用输出！！！
	}
}
inline void UpdateAve(int T){
	for(int i=1;i<=a[T].n;++i){
		if(a[T].e[i].roundAve&&a[T].e[i].hp>0){//如果有 Average 的技能附着
			--a[T].e[i].roundAve;//剩余回合数减一
			int hp=a[T].e[i].hp;
			int del=UpdateHp(a[T].e[i].hp,a[T].e[i].maxhp,-a[T].e[i].delAve);//扣血
			cout<<a[T].name<<' '<<a[T].e[i].id<<" took "<<del<<" damage from skill -> "<<a[T].e[i].hp<<"/"<<a[T].e[i].maxhp<<"\n";
		}
	}
}
```
- $\operatorname{Skill}$、$\operatorname{BasicAttack}$ 和 $\operatorname{SpeciAttack}$
```cpp
inline int DelHp(double atk,double def){//计算受到的伤害
	return int(floor(atk*1.0/def+1e-9));
}
inline double ClacAtk(double bas,double ski,double tea,double typ,double pos){//计算攻击强度
	return bas*ski*tea*typ*pos;
}
inline double ClacDef(double bas,double tea){//计算防御指数
	return bas*tea;
}
inline void UpdateHP(int &hp,int x){//更新血量
	hp-=min(hp,x);
}
inline void BasicAttack(int T,int p,int tar,double PosAtk){
	int hp=a[T^1].e[tar].hp;
	int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk,a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));//造成普通攻击伤害
	UpdateHP(a[T^1].e[tar].hp,del);
	cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
	a[T].e[p].skiatk=1;//技能加成变为 1
}
inline void SpeciAttack(int T,int p,int tar,double PosAtk){
	int hp=a[T^1].e[tar].hp;
	if(a[T].e[p].weaty==1){
		int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*1.25,a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));//基础攻击强度乘以 1.25
		UpdateHP(a[T^1].e[tar].hp,del);
		cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
	}
	if(a[T].e[p].weaty==2){
		double x=0;int y=a[T^1].e[tar].pos,i;
		x+=a[T^1].e[tar].hp!=0;
		for(i=y-1;i>=1;--i){if(a[T^1].e[a[T^1].pos[i]].hp!=0){break;}}tar=a[T^1].pos[i];//枚举西边的人
		x+=a[T^1].e[tar].hp!=0;
		for(i=y+1;i<=6;++i){if(a[T^1].e[a[T^1].pos[i]].hp!=0){break;}}tar=a[T^1].pos[i];//枚举东边的人
		x+=a[T^1].e[tar].hp!=0;
		x=135.0/x;//计算 x
		tar=a[T^1].pos[y];//先对目标造成伤害
		if(a[T^1].e[tar].hp!=0){
			int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*(x/100.0),a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
			UpdateHP(a[T^1].e[tar].hp,del);
			cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
			Passive1();//注意：一定要更新现在的被动技能！人死不能复生！！
		}
		for(i=y-1;i>=1;--i){if(a[T^1].e[a[T^1].pos[i]].hp!=0){break;}}tar=a[T^1].pos[i];
		if(a[T^1].e[tar].hp!=0){//再对西边的人造成伤害
			int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*(x/100.0),a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
			UpdateHP(a[T^1].e[tar].hp,del);
			cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
			Passive1();
		}
		for(i=y+1;i<=6;++i){if(a[T^1].e[a[T^1].pos[i]].hp!=0){break;}}tar=a[T^1].pos[i];
		if(a[T^1].e[tar].hp!=0){//最后对东边的人造成伤害
			int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*(x/100.0),a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
			UpdateHP(a[T^1].e[tar].hp,del);
			cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
			Passive1();
		}
	}
	if(a[T].e[p].weaty==3){//基本上和 2 一致，不再赘述
		int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*1.15,a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
		UpdateHP(a[T^1].e[tar].hp,del);
		cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
		Passive1();
		int y=a[T^1].e[tar].pos,i;
		for(i=y-1;i>=1;--i){if(a[T^1].e[a[T^1].pos[i]].hp!=0){break;}}tar=a[T^1].pos[i];
		if(a[T^1].e[tar].hp!=0){
			int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*0.23,a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
			UpdateHP(a[T^1].e[tar].hp,del);
			cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
			Passive1();
		}
		for(i=y+1;i<=6;++i){if(a[T^1].e[a[T^1].pos[i]].hp!=0){break;}}tar=a[T^1].pos[i];
		if(a[T^1].e[tar].hp!=0){
			int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*0.23,a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
			UpdateHP(a[T^1].e[tar].hp,del);
			cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
			Passive1();
		}
	}
	a[T].e[p].skiatk=1;//更新技能加成
}
inline void Skill(int T,int p,int tar){
	if(a[T].e[p].type==1){//Weak 的回血
		cout<<a[T].name<<" "<<a[T].e[p].id<<" applied "<<a[T].e[p].name<<" skill to "<<a[T].name<<" "<<tar<<"\n";
		int hp=a[T].e[tar].hp;
		int del=UpdateHp(a[T].e[tar].hp,a[T].e[tar].maxhp,ski[1][a[T].e[p].skilv]);
		if(hp!=a[T].e[tar].hp) cout<<a[T].name<<' '<<a[T].e[tar].id<<" recovered +"<<del<<" hp -> "<<a[T].e[tar].hp<<"/"<<a[T].e[tar].maxhp<<"\n";//回复量为 0 不用输出！！！
	}
	if(a[T].e[p].type==2){//Average 的持续伤害
		cout<<a[T].name<<" "<<a[T].e[p].id<<" applied "<<a[T].e[p].name<<" skill to "<<a[T^1].name<<" "<<tar<<"\n";
		a[T^1].e[tar].roundAve=3;a[T^1].e[tar].delAve=ski[2][a[T].e[p].skilv];
	}
	if(a[T].e[p].type==3){//Strong 的技能加成
		cout<<a[T].name<<" "<<a[T].e[p].id<<" applied "<<a[T].e[p].name<<" skill to "<<a[T].name<<" "<<tar<<"\n";
		a[T].e[tar].skiatk=ski[3][a[T].e[p].skilv];
	}
}
```
- $\operatorname{Print}$
```cpp
inline void Print(int T){
	cout<<a[T].name<<":";
	for(int i=1;i<=a[T].n;++i){//直接输出
		cout<<" "<<a[T].e[a[T].pos[i]].hp<<"/"<<a[T].e[a[T].pos[i]].maxhp;
	}
	cout<<"\n";
}
```
- $\operatorname{Win}$
```cpp
inline void Win(int T){
	for(int i=1;i<=a[T].n;++i){
		if(a[T].e[i].hp!=0){
			return;
		}
	}
	cout<<"Team "<<a[T^1].name<<" won.";//如果当前队伍全员阵亡，一定是另外一支队伍获胜
}
```
- $\operatorname{main}$
```cpp
signed main(){
	Input();//输入
	Playing();//战斗
	return 0;
}
```
完整代码（高清无码）：
```cpp
#include<bits/stdc++.h>
#define double long double
using namespace std;
struct Peoples{
	string name;int team,id,pos;
	double atk,def,weaatk,skiatk;
	int maxhp,hp,skilv,paslv,lev,weaty,type;
	int roundAve;double delAve;
	inline void Debug(){
		cout<<name<<"\n";
	}
};
struct Teams{
	int n,last;string name;
	Peoples e[10];int pos[10];
	double teamatk,teamdef,teamhp;
}a[2];
double posatk[6]={1.25,1,0.75,0,0.75,1};
double typatk[4][4]={{},{0,1,0.9,1.1},{0,1.1,1.0,0.9},{0,0.9,1.1,1}};
double ski[4][6]={{},{0,0.1,0.12,0.15,0.17,0.2},{0,0.06,0.07,0.08,0.09,0.1},{0,2.1,2.17,2.24,2.32,2.4}};
double pas[4][6]={{},{0,0.013,0.016,0.019,0.022,0.025},{0,0.01,0.02,0.03,0.04,0.05},{0,0.01,0.02,0.03,0.04,0.05}};
inline void Input(){
	cin>>a[0].n>>a[1].n;
	a[0].name="South";a[1].name="North";
	string s;getline(cin,s);
	for(int j=0;j<2;++j){
		a[j].teamatk=a[j].teamdef=a[j].teamhp=1;
		for(int i=1;i<=a[j].n;++i){
			getline(cin,s);
			if(s[0]=='W'){
				a[j].e[i].name="Weak";
				a[j].e[i].type=1;
			}
			else if(s[0]=='A'){
				a[j].e[i].name="Average";
				a[j].e[i].type=2;
			}
			else if(s[0]=='S'){
				a[j].e[i].name="Strong";
				a[j].e[i].type=3;
			}
			int now,cnt=0;double res=0;
			for(int k=0;k<s.size();++k){
				if(s[k]=='B'||s[k]=='G'||s[k]=='M'){
					a[j].e[i].weaty=s[k]=='B'?1:(s[k]=='G'?2:3);
				}
				if(s[k]=='='){
					++cnt;now=0;
					++k;while(s[k]>='0'&&s[k]<='9'){
						now=now*10+s[k]-'0';
						++k;
					}
					if(s[k]=='e'){
						res=now;
						for(int p=1;p<=s[k+2]-'0';++p){
							res/=10.0;
						}
					}
					switch(cnt){
						case 1:a[j].e[i].lev=now;
						case 2:a[j].e[i].maxhp=now;
						case 3:a[j].e[i].atk=res;
						case 4:a[j].e[i].def=res;
						case 5:a[j].e[i].skilv=now;
						case 6:a[j].e[i].paslv=now;
						case 7:a[j].e[i].weaatk=res;
					}
				}
			}
			a[j].e[i].hp=a[j].e[i].maxhp;
			a[j].e[i].team=j;a[j].e[i].id=i;
			a[j].e[i].skiatk=1;
		}
	}
	for(int j=0;j<2;++j){
		int cnt=0;
		for(int i=((a[j].n&1)?a[j].n:a[j].n-1);i>=1;i-=2){
			a[j].e[i].pos=++cnt;
		}
		for(int i=2;i<=a[j].n;i+=2){
			a[j].e[i].pos=++cnt;
		}
		for(int i=1;i<=a[j].n;++i){
			a[j].pos[a[j].e[i].pos]=i;
		}
	}
}
inline void Passive1(){
	for(int j=0;j<2;++j){
		double cnt1=0,cnt2=0,cnt3=0;
		a[j].teamatk=a[j].teamdef=1;a[j].teamhp=0;
		for(int i=1;i<=a[j].n;++i){
			if(a[j].e[i].type==1&&a[j].e[i].hp>0) cnt1+=pas[1][a[j].e[i].paslv];
			if(a[j].e[i].type==2&&a[j].e[i].hp>0) cnt2+=pas[2][a[j].e[i].paslv];
			if(a[j].e[i].type==3&&a[j].e[i].hp>0) cnt3+=pas[3][a[j].e[i].paslv];
		}
		cnt1=min(cnt1,0.05L);cnt2=min(cnt2,0.1L);cnt3=min(cnt3,0.1L);
		a[j].teamatk+=cnt3;a[j].teamdef+=cnt2;a[j].teamhp+=cnt1;
	}
}
inline int UpdateHp(int &hp,int maxhp,double delhp){
	if(delhp>0) hp=min(hp+int(floor(delhp*1.0*maxhp+1e-9)),maxhp);
	if(delhp<0) hp=max(hp-int(floor(-delhp*1.0*maxhp+1e-9)),0);
	if(delhp>0) return int(floor(delhp*1.0*maxhp+1e-9));
	if(delhp<0) return int(floor(-delhp*1.0*maxhp+1e-9));
	return -1;
}
inline void Passive2(int T){
	double cnt=0;bool g=0;
	for(int i=1;i<=a[T].n;++i){
		if(a[T].e[i].maxhp==a[T].e[i].hp||a[T].e[i].hp==0) continue;
		int hp=a[T].e[i].hp;
		int del=UpdateHp(a[T].e[i].hp,a[T].e[i].maxhp,a[T].teamhp);
		if(hp!=a[T].e[i].hp) cout<<a[T].name<<' '<<a[T].e[i].id<<" recovered +"<<del<<" hp -> "<<a[T].e[i].hp<<"/"<<a[T].e[i].maxhp<<"\n";
	}
}
inline void UpdateAve(int T){
	for(int i=1;i<=a[T].n;++i){
		if(a[T].e[i].roundAve&&a[T].e[i].hp>0){
			--a[T].e[i].roundAve;
			int hp=a[T].e[i].hp;
			int del=UpdateHp(a[T].e[i].hp,a[T].e[i].maxhp,-a[T].e[i].delAve);
			cout<<a[T].name<<' '<<a[T].e[i].id<<" took "<<del<<" damage from skill -> "<<a[T].e[i].hp<<"/"<<a[T].e[i].maxhp<<"\n";
		}
	}
}
inline int DelHp(double atk,double def){
	return int(floor(atk*1.0/def+1e-9));
}
inline double ClacAtk(double bas,double ski,double tea,double typ,double pos){
	return bas*ski*tea*typ*pos;
}
inline double ClacDef(double bas,double tea){
	return bas*tea;
}
inline void UpdateHP(int &hp,int x){
	hp-=min(hp,x);
}
inline void BasicAttack(int T,int p,int tar,double PosAtk){
	int hp=a[T^1].e[tar].hp;
	int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk,a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
	UpdateHP(a[T^1].e[tar].hp,del);
	cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
	a[T].e[p].skiatk=1;
}
inline void SpeciAttack(int T,int p,int tar,double PosAtk){
	int hp=a[T^1].e[tar].hp;
	if(a[T].e[p].weaty==1){
		int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*1.25,a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
		UpdateHP(a[T^1].e[tar].hp,del);
		cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
	}
	if(a[T].e[p].weaty==2){
		double x=0;int y=a[T^1].e[tar].pos,i;
		x+=a[T^1].e[tar].hp!=0;
		for(i=y-1;i>=1;--i){if(a[T^1].e[a[T^1].pos[i]].hp!=0){break;}}tar=a[T^1].pos[i];
		x+=a[T^1].e[tar].hp!=0;
		for(i=y+1;i<=6;++i){if(a[T^1].e[a[T^1].pos[i]].hp!=0){break;}}tar=a[T^1].pos[i];
		x+=a[T^1].e[tar].hp!=0;
		x=135.0/x;
		tar=a[T^1].pos[y];
		if(a[T^1].e[tar].hp!=0){
			int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*(x/100.0),a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
			UpdateHP(a[T^1].e[tar].hp,del);
			cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
			Passive1();
		}
		for(i=y-1;i>=1;--i){if(a[T^1].e[a[T^1].pos[i]].hp!=0){break;}}tar=a[T^1].pos[i];
		if(a[T^1].e[tar].hp!=0){
			int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*(x/100.0),a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
			UpdateHP(a[T^1].e[tar].hp,del);
			cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
			Passive1();
		}
		for(i=y+1;i<=6;++i){if(a[T^1].e[a[T^1].pos[i]].hp!=0){break;}}tar=a[T^1].pos[i];
		if(a[T^1].e[tar].hp!=0){
			int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*(x/100.0),a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
			UpdateHP(a[T^1].e[tar].hp,del);
			cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
			Passive1();
		}
	}
	if(a[T].e[p].weaty==3){
		int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*1.15,a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
		UpdateHP(a[T^1].e[tar].hp,del);
		cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
		Passive1();
		int y=a[T^1].e[tar].pos,i;
		for(i=y-1;i>=1;--i){if(a[T^1].e[a[T^1].pos[i]].hp!=0){break;}}tar=a[T^1].pos[i];
		if(a[T^1].e[tar].hp!=0){
			int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*0.23,a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
			UpdateHP(a[T^1].e[tar].hp,del);
			cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
			Passive1();
		}
		for(i=y+1;i<=6;++i){if(a[T^1].e[a[T^1].pos[i]].hp!=0){break;}}tar=a[T^1].pos[i];
		if(a[T^1].e[tar].hp!=0){
			int del=DelHp(ClacAtk(a[T].e[p].atk*a[T].e[p].weaatk*0.23,a[T].e[p].skiatk,a[T].teamatk,typatk[a[T].e[p].type][a[T^1].e[tar].type],PosAtk),ClacDef(a[T^1].e[tar].def,a[T^1].teamdef));
			UpdateHP(a[T^1].e[tar].hp,del);
			cout<<a[T^1].name<<" "<<a[T^1].e[tar].id<<" took "<<del<<" damage from "<<a[T].name<<" "<<a[T].e[p].id<<" -> "<<a[T^1].e[tar].hp<<"/"<<a[T^1].e[tar].maxhp<<"\n";
			Passive1();
		}
	}
	a[T].e[p].skiatk=1;
}
inline void Skill(int T,int p,int tar){
	if(a[T].e[p].type==1){
		cout<<a[T].name<<" "<<a[T].e[p].id<<" applied "<<a[T].e[p].name<<" skill to "<<a[T].name<<" "<<tar<<"\n";
		int hp=a[T].e[tar].hp;
		int del=UpdateHp(a[T].e[tar].hp,a[T].e[tar].maxhp,ski[1][a[T].e[p].skilv]);
		if(hp!=a[T].e[tar].hp) cout<<a[T].name<<' '<<a[T].e[tar].id<<" recovered +"<<del<<" hp -> "<<a[T].e[tar].hp<<"/"<<a[T].e[tar].maxhp<<"\n";
	}
	if(a[T].e[p].type==2){
		cout<<a[T].name<<" "<<a[T].e[p].id<<" applied "<<a[T].e[p].name<<" skill to "<<a[T^1].name<<" "<<tar<<"\n";
		a[T^1].e[tar].roundAve=3;a[T^1].e[tar].delAve=ski[2][a[T].e[p].skilv];
	}
	if(a[T].e[p].type==3){
		cout<<a[T].name<<" "<<a[T].e[p].id<<" applied "<<a[T].e[p].name<<" skill to "<<a[T].name<<" "<<tar<<"\n";
		a[T].e[tar].skiatk=ski[3][a[T].e[p].skilv];
	}
}
inline void Print(int T){
	cout<<a[T].name<<":";
	for(int i=1;i<=a[T].n;++i){
		cout<<" "<<a[T].e[a[T].pos[i]].hp<<"/"<<a[T].e[a[T].pos[i]].maxhp;
	}
	cout<<"\n";
}
inline void Win(int T){
	for(int i=1;i<=a[T].n;++i){
		if(a[T].e[i].hp!=0){
			return;
		}
	}
	cout<<"Team "<<a[T^1].name<<" won.";
}
inline void R(int Round){
	int t=Round&1;int p=a[t].last,tot=0;
	for(int i=a[t].last+1;;++i){
		if(i>a[t].n) i=1;
		++tot;
		if(a[t].e[i].hp>0){
			p=i;
			break;
		}
		if(tot==20) break;
	}
	if(tot==20){
		return;
	}
	a[t].last=p;
	string s;getline(cin,s);
	Passive1();Passive2(t);
	if(s[1]=='k'){
		Skill(t,p,s[13]-'0');
	}
	else{
		int cnt=0,now=0,tar,atk,ddg;
		for(int k=0;k<s.size();++k){
			if(s[k]=='='){
				++cnt;now=0;
				++k;while(s[k]>='0'&&s[k]<='9'){
					now=now*10+s[k]-'0';++k;
				}
				switch(cnt){
					case 1:tar=now;
					case 2:atk=now;
					case 3:ddg=now;
				}
			}
		}
		if(s[0]=='B'){
			BasicAttack(t,p,tar,posatk[((atk-ddg)%6+6)%6]);
		}
		else{
			SpeciAttack(t,p,tar,posatk[((atk-ddg)%6+6)%6]);
		}
	}
	UpdateAve(t^1);
	Print(1);Print(0);
	cout<<"\n";
}
inline void Playing(){
	int Q;cin>>Q;
	string s;getline(cin,s);
	for(int Round=0;Round<Q;++Round){
		R(Round);
	}
	Win(0);Win(1);
}
signed main(){
	Input();
	Playing();
	return 0;
}

```
