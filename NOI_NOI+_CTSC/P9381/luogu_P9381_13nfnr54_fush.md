# 题解-那些脑海里最珍贵的
## 题目链接  
[题目链接](https://www.luogu.com.cn/problem/P9381)
## 题意
题目的大意：先输入两个小队（南队、北队）每个人的角色，血量，攻击力，防御力，武器类型等基本信息。在每个回合，先判断这个回合行动的人，再输入这个回合的行动（普通攻击、特殊攻击、技能），在回合结束时输出两队每人的血量。
## 重点
**1. 写模拟题时**
  - 多读题，尽量写对每一个细节。  
  - 不要把所有代码放在主函数中，这样会特别乱，而且写完后调试的时候也会特别耗时间，把每一块代码放在不同的函数中会更方便。  
  - 一定要写注释，特别是变量名，不然在后面调试的时候根本不知道在写什么。  
  - 要保证代码结构清晰，保证代码可读性。

**2. 本题要注意的点**
  - 回血时，如果回血值为 $0$ 则**不用输出**。    
  - 攻击时，即使攻击值是 $0$ 也**需要输出**。    
  - 「Average」 的「主动技能」是在**使用的这队回合结束后扣血，对方的回合结束后不会扣血**，且输出格式与其他攻击不同。  
  - 注意每种角色的**被动技能的上限**，在计算的时候用 `min` 控制。  
- 「Weak」 的「被动技能」只在**本队回合开始**时回血，而 「Average」 和 「Strong」 的「被动技能」是**一直存在**的，除非他们「倒下」了。    
- 计算完一次攻击的**所有伤害**之后再把「技能加成」赋值为 $1$。  
- 注意每个人的编号与站位的区别。  


## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
enum HR/*种群*/{week=0,average=1,strong=2};
enum T/*队伍*/{north=1,south=0};
enum AT/*武器种类*/{B=1,G=2,M=3};
struct human{//人 
	HR race;//人种 
	string race2;//人种 
	int level;//血量，体力值
	int max_level;//最大血量 
	int Lv;//等级
	double b_attack;//基础攻击指数
	double b_defense;//基础防御指数
	int s_skill_Lv;//主动技能等级
	int p_skill_Lv;//被动技能等级
	AT type;//武器种类 
	double arm_attack;//武器攻击力
	bool die;//死亡 
	int position;//站位 
	double s_bonu;//技能加成 
	int a_skill_Lv;//a技能层数 
	int a_skill_att;//a技能伤害 
};
struct team{//队伍 
	human t[8];
	double att_bonu;//攻击加成
	double def_bonu;//防御加成 
	double re_bl_speed;//回血速度 
	int num;//剩余人数 
	int ans;//总人数
	int last;//上一个行动的人 
	string name;//队伍名字（南，北） 
}ranks[2];
double wps[]={0,0.013,0.016,0.019,0.022,0.025};//w的被动技能 
double wss[]={0,0.1,0.12,0.15,0.17,0.2};//w的主动技能 
double aps[]={0,0.01,0.02,0.03,0.04,0.05};//a的被动技能 
double ass[]={0,0.06,0.07,0.08,0.09,0.1};//a的主动技能 
double sps[]={0,0.01,0.02,0.03,0.04,0.05};//s的被动技能 
double sss[]={0,2.1,2.17,2.24,2.32,2.4};//s的主动技能
int forma[7]={0,3,4,2,5,1,6}/*对照*/;
double dire_bonu(int attpos/*攻击方位*/,int defpos/*防御方位*/){//方位加成 
	double t[]={1.25,1,0.75,0,0.75,1};
	int x=abs(attpos-defpos)%6;
	return t[x];
}
double race_restraint(HR atter/*攻击者*/,HR defer/*防御者*/){//种类克制 
	double t[3][3]{
		{1,0.9,1.1},
		{1.1,1,0.9},
		{0.9,1.1,1.0}
	} ;
	return t[atter][defer];
}
void down(team &de,human &dead){//料理后事 
	dead.die=0;
	de.num--;
	dead.a_skill_Lv=0;
	if(dead.race==0)de.re_bl_speed-=wps[dead.p_skill_Lv];
	if(dead.race==1)de.def_bonu-=aps[dead.p_skill_Lv];
	if(dead.race==2)de.att_bonu-=sps[dead.p_skill_Lv];
	dead.level=0;
}
void attack(human &atter/*攻击者*/,human &defer/*防御者*/,team att,team &def,
			 double A/*基础攻击强度*/,int attpos,int defpos){//攻击
	if(!defer.die)return ;
	double B=atter.s_bonu;//技能加成 
	double C=min(att.att_bonu+1,1.1);//队伍攻击加成 
	double D=race_restraint(atter.race,defer.race);//种族克制 
	double E=dire_bonu(attpos,defpos);//方位加成 
	double x=A*B*C*D*E;//攻击强度 
	double F=defer.b_defense;//基础防御指数
	double G=min(def.def_bonu+1,1.1);//队伍防御加成 
	double y=F*G;//防御指数 
	int z=floor(x/y);
	defer.level=max(0,defer.level-z);
	if(defer.level<=0)down(def,defer);
	cout<<def.name<<" "<<defer.position<<" took "<<z<<" damage from ";
	cout<<att.name<<" "<<atter.position<<" -> "<<defer.level<<"/"<<defer.max_level<<endl;
}
void com_attack(human &atter,human &defer,team att,team &def,int attpos,int defpos){//基础攻击
	attack(atter,defer,att,def,atter.b_attack*atter.arm_attack,attpos,defpos);
	atter.s_bonu=1;
}
void spe_att_B(human &atter,human &defer,team att,team &def,int attpos,int defpos){//特殊攻击B 
	attack(atter,defer,att,def,atter.b_attack*atter.arm_attack*1.25,attpos,defpos); 
	atter.s_bonu=1;
}
void spe_att_G(human &atter,human &defer,team att,team &def,int defer1,int attpos,int defpos){//特殊攻击G
	int s=1,l=0,r=0;
	for(int i=defer1-1;i>=1;i--)//左侧的人 
		if(def.t[i].die){
			s++,l=i;
			break;
		}
	for(int i=defer1+1;i<=6;i++)//右侧的人 
		if(def.t[i].die){
			s++,r=i;
			break;
		}
	attack(atter,defer,att,def,atter.b_attack*atter.arm_attack*1.35/s,attpos,defpos);
	if(l)attack(atter,def.t[l],att,def,atter.b_attack*atter.arm_attack*1.35/s,attpos,defpos);
	if(r)attack(atter,def.t[r],att,def,atter.b_attack*atter.arm_attack*1.35/s,attpos,defpos);
	atter.s_bonu=1;
}
void spe_att_M(human &atter,human &defer,team att,team &def,int defer1,int attpos,int defpos){//特殊攻击M
	int l=0,r=0;
	for(int i=defer1-1;i>=1;i--)//左侧的人 
		if(def.t[i].die){
			l=i;break;
		}
	for(int i=defer1+1;i<=6;i++)//右侧的人 
		if(def.t[i].die){
			r=i;break;
		}
	attack(atter,defer,att,def,atter.b_attack*atter.arm_attack*1.15,attpos,defpos);
	if(l)attack(atter,def.t[l],att,def,atter.b_attack*atter.arm_attack*0.23,attpos,defpos);
	if(r)attack(atter,def.t[r],att,def,atter.b_attack*atter.arm_attack*0.23,attpos,defpos);
	atter.s_bonu=1;
}
void w_skill(human &rec,string att,double re_bonu){//w的技能 
	if(rec.max_level==rec.level||!rec.die)return;
	int x=floor(rec.max_level*re_bonu);
	if(x<=0)return;
	rec.level=min(rec.max_level,rec.level+x);
	cout<<att<<" "<<rec.position<<" recovered +"<<x<<" hp -> "<<rec.level<<"/"<<rec.max_level<<endl;
}
void a_skill(human atter,human &defer){//a的特殊技能 
	defer.a_skill_Lv=3;
	defer.a_skill_att=floor(defer.max_level*ass[atter.s_skill_Lv]);
}
void s_skill(human atter,human &rec){//s的特殊技能
	 rec.s_bonu=sss[atter.s_skill_Lv];
}
int mover(team move,int round){//行动者 
	int l=0;
	if(round>0)
		for(int i=move.last+1;i<=move.ans;i++)
			if(move.t[forma[i]].die)return i;
	for(int i=1;i<=move.ans;i++)
		if(move.t[forma[i]].die)return i;
}
void into(T a,int n){
	ranks[a].num=n;
	ranks[a].ans=n;
	for(int i=1;i<=n;i++){
		int k=forma[i];
		char x[10];
		char c;
		scanf("%s Lv=%d maxhp=%d atk=%lf def=%lf skillLv=%d passivesklLv=%d %c weaponatk=%lf",x,
				&ranks[a].t[k].Lv,&ranks[a].t[k].max_level,&ranks[a].t[k].b_attack,&ranks[a].t[k].b_defense,
				&ranks[a].t[k].s_skill_Lv,&ranks[a].t[k].p_skill_Lv,&c,&ranks[a].t[k].arm_attack);
		int len = strlen(x);
		for(int l=0;l<len;l++)ranks[a].t[k].race2+=x[l];
		ranks[a].t[k].s_bonu=1;
		ranks[a].t[k].level=ranks[a].t[k].max_level;
		ranks[a].t[k].position=i;
		ranks[a].t[k].die=1;
		human t1=ranks[a].t[k];
		if(ranks[a].t[k].race2=="Weak")ranks[a].t[k].race=week,ranks[a].re_bl_speed+=wps[t1.p_skill_Lv];
		else if(ranks[a].t[k].race2=="Average")ranks[a].t[k].race=average,ranks[a].def_bonu+=aps[t1.p_skill_Lv];
		else if(ranks[a].t[k].race2=="Strong")ranks[a].t[k].race=strong,ranks[a].att_bonu+=sps[t1.p_skill_Lv];
		if(c=='B')ranks[a].t[k].type=B;
		if(c=='G')ranks[a].t[k].type=G;
		if(c=='M')ranks[a].t[k].type=M;
	}
}
void summary(){
	cout<<"North:";
	for(int j=1;j<=6;j++)
	if(ranks[1].t[j].max_level)
		cout<<" "<<ranks[1].t[j].level<<"/"<<ranks[1].t[j].max_level;
	cout<<endl;
	cout<<"South:";
	for(int j=1;j<=6;j++)
	if(ranks[0].t[j].max_level)
		cout<<" "<<ranks[0].t[j].level<<"/"<<ranks[0].t[j].max_level;
	cout<<endl;
	cout<<endl;
}
int main(){
	int n,m,k;
	cin>>n>>m;
	ranks[1].name="North";
	ranks[0].name="South";
	into(south,n);
	into(north,m);
	cin>>k;
	for(int i=0;i<k;i++){
		team move=ranks[i%2];
		int l=i%2,r=(i+1)%2,round=(i+1)/2;
		for(int j=1;j<=move.ans;j++)
			w_skill(ranks[l].t[forma[j]],move.name,min(move.re_bl_speed,0.05));
		char x[20];
		scanf("%s ",x);
		int atter1=mover(move,round);
		int atter2=forma[atter1];
		ranks[l].last=atter1;
		if(x[0]=='B'){//普通攻击 
			int defer,attpos,defpos;
			scanf("target=%d atkpos=%d ddgpos=%d",&defer,&attpos,&defpos);
			com_attack(ranks[l].t[atter2],ranks[r].t[forma[defer]],move,ranks[r],attpos,defpos);
		}
		else if(x[1]=='p'){//特殊攻击 
			int defer,attpos,defpos;
			scanf("target=%d atkpos=%d ddgpos=%d",&defer,&attpos,&defpos);
			switch(move.t[atter2].type){
				case B:
					spe_att_B(ranks[l].t[atter2],ranks[r].t[forma[defer]],move,ranks[r],attpos,defpos);
					break;
				case G:
					spe_att_G(ranks[l].t[atter2],ranks[r].t[forma[defer]],move,ranks[r],forma[defer],attpos,defpos);
					break;
				case M:
					spe_att_M(ranks[l].t[atter2],ranks[r].t[forma[defer]],move,ranks[r],forma[defer],attpos,defpos);
					break;
			}
		}
		else{//主动技能 
			int rec;
			scanf("target=%d",&rec);
			switch(move.t[atter2].race){
				case week:
					cout<<move.name<<" "<<atter1<<" applied "<<ranks[l].t[atter2].race2<<" skill to ";
					cout<<move.name<<" "<<rec<<endl;
					w_skill(ranks[l].t[forma[rec]],move.name,wss[move.t[atter2].s_skill_Lv]);
					break;
				case average:
					cout<<move.name<<" "<<atter1<<" applied "<<move.t[atter2].race2<<" skill to ";
					cout<<ranks[r].name<<" "<<rec<<endl;
					a_skill(move.t[atter2],ranks[r].t[forma[rec]]);
					break;
				case strong:
					cout<<move.name<<" "<<atter1<<" applied "<<ranks[l].t[atter2].race2<<" skill to "<<move.name<<" "<<rec<<endl;
					s_skill(move.t[atter2],ranks[l].t[forma[rec]]);
					break;
			}
			//<team> <id> applied <type> skill to <targetteam> <targetid>
		}
		for(int l=1;l<=6;l++){//a的标记 
			int j=forma[l];
			if(ranks[r].t[j].a_skill_Lv&&ranks[r].t[j].die){
				ranks[r].t[j].level=max(0,ranks[r].t[j].level-ranks[r].t[j].a_skill_att);
				ranks[r].t[j].a_skill_Lv--;
				cout<<ranks[r].name<<" "<<ranks[r].t[j].position<<" took "<<ranks[r].t[j].a_skill_att<<" damage from skill -> ";
				cout<<ranks[r].t[j].level<<"/"<<ranks[r].t[j].max_level<<endl;
				if(ranks[r].t[j].level<=0)down(ranks[r],ranks[r].t[j]);
			}
	}
		summary();
	}
	if(!ranks[1].num)cout<<"Team South won.";
	if(!ranks[0].num)cout<<"Team North won.";
	return 0;
}
```
