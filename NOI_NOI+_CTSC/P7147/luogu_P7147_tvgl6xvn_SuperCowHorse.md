耗费 $9.5$ Hours，终于写出了自己第一道大模拟，纪念一下。

---

~~这种题对那种麻将意识从小培养的家庭的孩子来说，是很容易的。~~

好吧，也不是很容易。~~但我真的从小培养麻将。~~

---
[传送门](https://www.luogu.com.cn/problem/P7147)。

那我们就一个个函数来看吧（若遇到了前面没有讲到的函数，那么应该在下面或最后完整代码中，因为按本篇文章的顺序写逻辑方面更好理解，作者语文不好，请见谅 qwq，若实在找不到，请打开博客详情页，Ctrl+F）：

## 预处理
我们预处理出每张牌的**价值**。注意，这里的价值指：若有重复元素，出牌的先后顺序，对每种牌进行标号。如："M"牌的价值为 $1$，"PASS"牌的价值为 $37$，到时候只要读取价值取最大的出就可以了。顺便再确定初始的出牌顺序，和每个价值对应的牌。
``` cpp
string Mah_Jong[50]={//每一个价值代表的牌
	"",
	"1M","2M","3M","4M","5M","6M","7M","8M","9M",
	"1P","2P","3P","4P","5P","6P","7P","8P","9P",
	"1S","2S","3S","4S","5S","6S","7S","8S","9S",
	"E","S","W","N","B","F","Z",
	"DOUBLE","REVERSE","PASS"
};
string People=" ABCD";//People[i] 表示第 i 个人
inline void Init(){
	Reverse();//确定出牌顺序
	level["PASS"]=37;level["REVERSE"]=36;level["DOUBLE"]=35;
	level["Z"]=34;level["F"]=33;level["B"]=32;level["N"]=31;level["W"]=30;level["S"]=29;level["E"]=28;
	level["9S"]=27;level["8S"]=26;level["7S"]=25;level["6S"]=24;level["5S"]=23;level["4S"]=22;level["3S"]=21;level["2S"]=20;level["1S"]=19;
	level["9P"]=18;level["8P"]=17;level["7P"]=16;level["6P"]=15;level["5P"]=14;level["4P"]=13;level["3P"]=12;level["2P"]=11;level["1P"]=10;
	level["9M"]=9;level["8M"]=8;level["7M"]=7;level["6M"]=6;level["5M"]=5;level["4M"]=4;level["3M"]=3;level["2M"]=2;level["1M"]=1;
    //确定每张牌价值
}
```

## 输入
我们将 $148$ 张麻将牌按顺序存入 `Mahjong` 数组中，方便以后摸牌。
``` cpp
inline int Get(int i){
	return (i+3)%4+1;
}
inline void Input(){
	for(int i=1;i<=148;++i){
		cin>>Mahjong[i];
	}
}
inline void TakeUpCard(){
	for(int i=1;i<=52;++i){
		int p=Get(i);
		a[p].AddCard(level[Mahjong[i]]);//将牌添加到 i 的牌组
		cout<<People[p]<<" IN "<<Mahjong[i]<<"\n";
	}
	now=52;
}
```
## 回合

这里的东西有点多，我们按顺序一一讲解函数：

首先先枚举每一个人的顺序：

``` cpp
for(int i=1;now<148;i=a[i].next)//a[i].next 表示下家
```

由于人是可以吃或碰的，这时候他就不能再摸牌，我们就可以用一个 `flg` 记录下一个人要不要摸牌，然后进行摸牌操作。注意，摸牌的时候，有可能会自摸，记录一下即可：
``` cpp
if(!flg){
	cout<<People[i]<<" IN "<<Mahjong[++now]<<"\n";//输出摸到那张牌
	a[i].AddCard(level[Mahjong[now]]);//加牌
	if(a[i].DIST()==0){//a[i].DIST() 表示和牌距离
//		a[i].Debug(i);
		cout<<People[i]<<" SELFDRAWN"<<"\n";
		cout<<People[i]<<" WIN"<<"\n";
		return;//直接返回
	}
}
```
然后是出牌。先将 `flg` 清零，然后计算出那张牌**既可以使和牌距离减小，也有最大的价值**（注：技能牌"PASS"，"REVERSE"，"DOUBLE"要先出）。
``` cpp
//a[i].Debug(i);
flg=0;
int s=a[i].Clac();//计算出哪张卡最优
a[i].DelCard(s);//删除价值为 s 的卡
if(s==37){//PASS
	cout<<People[i]<<" OUT PASS "<<People[a[i].next]<<"\n";//PASS 特判
	i=a[i].next;//下家跳过（因为循环里还有一个 i=a[i].next，相当于跳了一家）
	continue;
}
cout<<People[i]<<" OUT "<<Mah_Jong[s]<<"\n";//输出出了哪张牌
if(s==36){//REVERSE
	Reverse();
	continue;
}
if(s==35){//DOUBLE
	i=a[i].pres;//a[i].pres 表示上家
	continue;
}
```
由题目，荣和优先级大于吃和碰，所以，先判断荣和：加进某张牌后，和牌距离是否为 $0$。
``` cpp
for(int j=a[i].next;j!=i;j=a[j].next){//枚举 j 能否荣和，因为有截胡的可能，所以要按下家枚举
	if(i==j) continue;
	a[j].AddCard(s);//添加 s 牌
	if(a[j].DIST()==0){//荣和了
		cout<<People[j]<<" RON"<<"\n";
		cout<<People[j]<<" WIN"<<"\n";
		return;//直接返回
	}
	a[j].DelCard(s);//删除 s 牌
}
```
然后是碰。与荣和类似。
``` cpp
bool fl=0;
for(int j=a[i].next;j!=i;j=a[j].next){//枚举 j
	if(a[j].CheckPong(s)){//如果能碰
		cout<<People[j]<<" PONG "<<Mah_Jong[s]<<" "<<Mah_Jong[s]<<" "<<Mah_Jong[s]<<"\n";
		i=a[j].pres;flg=1;//记录：下一个出牌的是 j，不能摸牌
		fl=1;break;//记录：碰了，直接下一轮
	}
}
if(fl) continue;//如果碰了直接下一轮
```
然后是吃。注意，这里的吃只能下家吃。~~虽然来做这道题的基本都会麻将但是也强调一下~~：
``` cpp
int j=a[i].next;
if(a[j].CheckChow(s)){//如果能吃
	cout<<People[j]<<" CHOW "<<Mah_Jong[chow[0]]<<" "<<Mah_Jong[chow[1]]<<" "<<Mah_Jong[chow[2]]<<"\n";//输出
	i=a[j].pres;//记录：下一个出牌的是 j
	flg=1;//记录：下一轮不能摸牌
	continue;
}
```
对了，别忘了判断流局。只需在最后加一段：
``` cpp
cout<<"DRAW"<<"\n";
```
就行。

好啦，$\operatorname{Playing}$ 函数就写完了。放个完整代码：
``` cpp
inline void Playing(){
	bool flg=0;
	for(int i=1;now<148;i=a[i].next){
		if(!flg){
			cout<<People[i]<<" IN "<<Mahjong[++now]<<"\n";
			a[i].AddCard(level[Mahjong[now]]);
			if(a[i].DIST()==0){
//				a[i].Debug(i);
				cout<<People[i]<<" SELFDRAWN"<<"\n";
				cout<<People[i]<<" WIN"<<"\n";
				return;
			}
		}
//		a[i].Debug(i);
		flg=0;
		int s=a[i].Clac();
		a[i].DelCard(s);
		if(s==37){
			cout<<People[i]<<" OUT PASS "<<People[a[i].next]<<"\n";
			i=a[i].next;
			continue;
		}
		cout<<People[i]<<" OUT "<<Mah_Jong[s]<<"\n";
		if(s==36){
			Reverse();
			continue;
		}
		if(s==35){
			i=a[i].pres;
			continue;
		}
		for(int j=a[i].next;j!=i;j=a[j].next){
			if(i==j) continue;
			a[j].AddCard(s);
			if(a[j].DIST()==0){
				cout<<People[j]<<" RON"<<"\n";
				cout<<People[j]<<" WIN"<<"\n";
				return;
			}
			a[j].DelCard(s);
		}
		bool fl=0;
		for(int j=a[i].next;j!=i;j=a[j].next){
			if(a[j].CheckPong(s)){
				cout<<People[j]<<" PONG "<<Mah_Jong[s]<<" "<<Mah_Jong[s]<<" "<<Mah_Jong[s]<<"\n";
				i=a[j].pres;flg=1;
				fl=1;break;
			}
		}
		if(fl) continue;
		int j=a[i].next;
		if(a[j].CheckChow(s)){
			cout<<People[j]<<" CHOW "<<Mah_Jong[chow[0]]<<" "<<Mah_Jong[chow[1]]<<" "<<Mah_Jong[chow[2]]<<"\n";
			i=a[j].pres;
			flg=1;
			continue;
		}
	}
	cout<<"DRAW"<<"\n";
}
```
然后就是刚才咕咕咕的函数了。
首先是 $\operatorname{Reverse}$（很好理解）：
``` cpp
inline void Reverse(){//翻转顺序
	if(a[1].next==2){
		a[1].next=4;a[2].next=1;a[3].next=2;a[4].next=3;
		a[1].pres=2;a[2].pres=3;a[3].pres=4;a[4].pres=1;
	}
	else{
		a[1].next=2;a[2].next=3;a[3].next=4;a[4].next=1;
		a[1].pres=4;a[2].pres=1;a[3].pres=2;a[4].pres=3;
	}
}
```
其他函数我都放在了一个 `struct` 类型的容器里。

首先是加牌，删牌：
``` cpp
inline void AddCard(int s){//加牌
	++cnt[s];++tot;//cnt 是桶，tot 是牌数
}
inline void DelCard(int s){//删牌
	--cnt[s];--tot;
}
```
然后是计算下一张牌该出什么（$\operatorname{Clac}$）：
``` cpp
inline int Clac(){
	if(cnt[37]){return 37;}//有 PASS
	if(cnt[36]){return 36;}//有 REVERSE
	if(cnt[35]){return 35;}//有 DOUBLE
	priority_queue<node>q;//堆，计算哪一张牌最优
	for(int i=1;i<=34;++i){
		if(!cnt[i]) continue;
		DelCard(i);//删牌（即出了这张牌）
		q.push(node{i,DIST()});//入堆
		AddCard(i);//加回来
	}
	int s=q.top().id;//取最优
	return s;
}
```
至于 `node`，我使用了重载运算符进行堆排与计算，~~不会的可以 Bing 一下~~：
``` cpp
struct node{
	int id,dis;//牌的编号与打出后的向听（和牌距离）
	inline bool operator <(const node &tmp)const{
		return tmp.dis==dis?tmp.id>id:tmp.dis<dis;
	}
};
```
然后就是碰了。碰好一点，没有大分讨（分类讨论）：
``` cpp
inline void Pong(int s){
	DelCard(s);DelCard(s);//删除两张“碰牌”
}
inline bool CheckPong(int s){
	if(cnt[s]<2) return 0;//如果没有两张就不能碰
	int oldDist=DIST();//原本的和牌距离
	DelCard(s);DelCard(s);//假如要碰
	int newDist=DIST();//现在的和牌距离
	AddCard(s);AddCard(s);//加回来
	if(oldDist<=newDist){//没有严格减小
		return 0;//不能碰
	}
	Pong(s);//否则就碰
	return 1;
}
```
然后是吃。由于 1 万，1 条，1 筒等特殊的不能吃的情况存在，我们需要分类讨论：
``` cpp
inline void Chow(int s1,int s2,int s3){//吃
	chow[0]=s1;chow[1]=s2;chow[2]=s3;
	sort(chow,chow+3);//题目中说要从大到小输出
	DelCard(s2);DelCard(s3);//删除
}
inline bool CheckChow(int s){
	if(s>=28) return 0;//如果是东南西北红中白就不能吃
	int oldDist=DIST();//原本的和牌距离
	int newDist;
	if(s==1||s==10||s==19){//1万，1条，1筒
		int s2=s+1,s3=s+2;//只能和 2,3 吃
		if(!cnt[s2]||!cnt[s3]) return 0;//如果没有就不能吃
		DelCard(s2);DelCard(s3);//删除
		newDist=DIST();//计算新的和牌距离
		AddCard(s2);AddCard(s3);//加回来
		if(oldDist<=newDist) return 0;//如果不优就不吃
		Chow(s,s2,s3);//否则就吃
		return 1;
	}
	if(s==9||s==18||s==27){//9万，9条，9筒
		int s2=s-1,s3=s-2;//只能和 7,8 吃
		if(!cnt[s2]||!cnt[s3]) return 0;//如果没有就不能吃
		DelCard(s2);DelCard(s3);//删除
		newDist=DIST();//计算新的和牌距离
		AddCard(s2);AddCard(s3);//加回来
		if(oldDist<=newDist) return 0;//如果不优就不吃
		Chow(s,s2,s3);//否则就吃
		return 1;
	}
	for(int i=0;i<3;++i){//枚举每种碰的情况
		if((s==2||s==11||s==20)&&i==2) continue;//2万，2条，2筒不能和 0,1 吃
		if((s==8||s==17||s==26)&&i==0) continue;//8万，8条，8筒不能和 9,10 吃
		int s2=s+dx[i];
		int s3=s+dy[i];
		if(!cnt[s2]||!cnt[s3]) continue;//如果没有就不能吃
		DelCard(s2);DelCard(s3);//删除
		newDist=DIST();//计算新的和牌距离
		AddCard(s2);AddCard(s3);//加回来
		if(oldDist<=newDist) continue;//如果不优就不吃
		Chow(s,s2,s3);//否则就吃（因为枚举顺序，直接吃就行）
		return 1;
	}
	return 0;
}
```
代码中的 $dx,dy$ 指吃的距离：
``` cpp
const int dx[]={2,1,-2};
const int dy[]={1,-1,-1};
```
~~还有 `Denug` 函数，可以帮你查错，功能是输出每一回合某人的手牌：~~
``` cpp
inline void Debug(int p){
	cout<<"Now,Player "<<People[p]<<" "<<"has these following MahJongs:\n";
	for(int i=1;i<=37;++i){//输出
		for(int j=1;j<=cnt[i];++j){
			cout<<Mah_Jong[i]<<" ";
		}
	}
	cout<<"\n";
}
```
还有一个天坑：计算和牌距离。

这需要用一些动态规划的知识。

我们定义一个状态，$f_{i,j,k,l,g}$ 表示枚举到第 $i$ 张牌（注意是全局的所有牌，不是每一个人的手牌），已经有了 $j$ 个顺子和刻子，$k$ 个对子，单牌 $l$ 个，快成为顺子（差一个）有 $g$ 个的和牌距离。

如何转移？

我们可以枚举这第 $i+1$ 张牌需要多少张（至少 $l+g$ 张，需要组成对子和顺子）。枚举 $o=[l+g,4]$，然后转移：

由于 $l+g$ 个拿去当顺子了，还有 $o-l-g$ 个剩下的，我么在上面做文章：

1. 剩下的牌有 $3$ 张以上，我们可以拿它做刻子。

1. 剩下的牌有 $2$ 张以上且**没有对子**（有 $2$ 个对子就胡不了了，~~7 对子没法赢~~）。

1. 剩下的牌有 $2$ 张一下，没法组牌，直接转移。
``` cpp
inline int Dist(){
	memset(f,0x3f,sizeof(f));//初始化
	f[0][0][0][0][0]=0;//初始化
	int x=tot/3;//计划要凑 x 个刻子、顺子
	for(int i=0;i<34;++i){//枚举 i
		for(int j=0;j<=x;++j){//枚举 j
			for(int k=0;k<=1;++k){//枚举 k
				for(int l=0;l<=2&&l+j<=x;++l){//枚举 l
					for(int g=0;g<=2&&l+j+g<=x;++g){//枚举 g
						if(f[i][j][k][l][g]<=20){//如果此状态可以转移，则刷表
							for(int o=l+g;o<=4;++o){//枚举 o
								int s=f[i][j][k][l][g]+max(0,o-cnt[i+1]);
								int t=o-l-g;//剩下 t 个
								if(t>=3&&j+l+1<=x){//做刻子、顺子
									f[i+1][j+l+1][k][g][t-3]=min(f[i+1][j+l+1][k][g][t-3],s);
								}
								if(t>=2&&!k){//组对子
									f[i+1][j+l][k+1][g][t-2]=min(f[i+1][j+l][k+1][g][t-2],s);
								}
								if(t<=2){//直接转移
										f[i+1][j+l][k][g][t]=min(f[i+1][j+l][k][g][t],s);
								}
							}
						}
						if(i%9==0||i>=27) break;//东南西北中发白没法转移，9万、9条、9筒开头组不了顺子
					}
					if(i%9==0||i>=27) break;
				}
			}
		}
	}
	return f[34][x][1][0][0];//返回
}
```
好啦！放一个 `struct` 容器：
``` cpp
struct Person{
	int next,pres;
	int tot;
	int cnt[50];
	int f[50][5][2][3][3];
	inline int Dist(){
		memset(f,0x3f,sizeof(f));
		f[0][0][0][0][0]=0;
		int x=tot/3;
		for(int i=0;i<34;++i){
			for(int j=0;j<=x;++j){
				for(int k=0;k<=1;++k){
					for(int l=0;l<=2&&l+j<=x;++l){
						for(int g=0;g<=2&&l+j+g<=x;++g){
							if(f[i][j][k][l][g]<=20){
								for(int o=l+g;o<=4;++o){
									int s=f[i][j][k][l][g]+max(0,o-cnt[i+1]);
									int t=o-l-g;
									if(t>=3&&j+l+1<=x){
										f[i+1][j+l+1][k][g][t-3]=min(f[i+1][j+l+1][k][g][t-3],s);
									}
									if(t>=2&&!k){
										f[i+1][j+l][k+1][g][t-2]=min(f[i+1][j+l][k+1][g][t-2],s);
									}
									if(t<=2){
										f[i+1][j+l][k][g][t]=min(f[i+1][j+l][k][g][t],s);
									}
								}
							}
							if(i%9==0||i>=27) break;
						}
						if(i%9==0||i>=27) break;
					}
				}
			}
		}
		return f[34][x][1][0][0];
	}
	inline void AddCard(int s){
		++cnt[s];++tot;
	}
	inline void DelCard(int s){
		--cnt[s];--tot;
	}
	inline int DIST(){
		return Dist();
	}
	inline int Clac(){
		if(cnt[37]){return 37;}
		if(cnt[36]){return 36;}
		if(cnt[35]){return 35;}
		priority_queue<node>q;
		for(int i=1;i<=34;++i){
			if(!cnt[i]) continue;
			DelCard(i);
			q.push(node{i,DIST()});
			AddCard(i);
		}
		int s=q.top().id;
		return s;
	}
	inline void Pong(int s){
		DelCard(s);DelCard(s);
	}
	inline bool CheckPong(int s){
		if(cnt[s]<2) return 0;
		int oldDist=DIST();
		DelCard(s);DelCard(s);
		int newDist=DIST();
		AddCard(s);AddCard(s);
		if(oldDist<=newDist){
			return 0;
		}
		Pong(s);
		return 1;
	}
	inline void Chow(int s1,int s2,int s3){
		chow[0]=s1;chow[1]=s2;chow[2]=s3;
		sort(chow,chow+3);
		DelCard(s2);DelCard(s3);
	}
	inline bool CheckChow(int s){
		if(s>=28) return 0;
		int oldDist=DIST();
		int newDist;
		if(s==1||s==10||s==19){
			int s2=s+1,s3=s+2;
			if(!cnt[s2]||!cnt[s3]) return 0;
			DelCard(s2);DelCard(s3);
			newDist=DIST();
			AddCard(s2);AddCard(s3);
			if(oldDist<=newDist) return 0;
			Chow(s,s2,s3);
			return 1;
		}
		if(s==9||s==18||s==27){
			int s2=s-1,s3=s-2;
			if(!cnt[s2]||!cnt[s3]) return 0;
			DelCard(s2);DelCard(s3);
			newDist=DIST();
			AddCard(s2);AddCard(s3);
			if(oldDist<=newDist) return 0;
			Chow(s,s2,s3);
			return 1;
		}
		for(int i=0;i<3;++i){
			if((s==2||s==11||s==20)&&i==2) continue;
			if((s==8||s==17||s==26)&&i==0) continue;
			int s2=s+dx[i];
			int s3=s+dy[i];
			if(!cnt[s2]||!cnt[s3]) continue;
			DelCard(s2);DelCard(s3);
			newDist=DIST();
			AddCard(s2);AddCard(s3);
			if(oldDist<=newDist) continue;
			Chow(s,s2,s3);
			return 1;
		}
		return 0;
	}
	inline void Debug(int p){
		cout<<"Now,Player "<<People[p]<<" "<<"has these following MahJongs:\n";
		for(int i=1;i<=37;++i){
			for(int j=1;j<=cnt[i];++j){
				cout<<Mah_Jong[i]<<" ";
			}
		}
		cout<<"\n";
	}
}a[5];
```

完整代码（高清无注释）：
``` cpp
#include<bits/stdc++.h>
using namespace std;

//----------Set----------

//Define.
#define pb push_back
#define mp make_pair
#define fi first
#define se second

//Typedef.
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
typedef unsigned int ui;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
typedef vector<int> vi;
typedef vector<ll> vl;
typedef vector<pii> vpii;
typedef vector<pll> vpll;
typedef map<int,int> mii;
typedef map<int,bool> mib;
typedef map<string,int> msi;
typedef map<string,bool> msb;
typedef map<pii,pii> mpp;

//Const.
const int maxn=1e5+5;
const int maxm=1e5+5;
const ll inf=0x3f3f3f3f;
const int mod=998244353;
const ld eps=1e-6;
const ld dl=0.9969;
const int dx[]={2,1,-2};
const int dy[]={1,-1,-1};

//----------Finished----------
map<string,int>level;
int now;
const int m=37;
string Mahjong[150];
string People=" ABCD";
struct node{
	int id,dis;
	inline bool operator <(const node &tmp)const{
		return tmp.dis==dis?tmp.id>id:tmp.dis<dis;
	}
};
string Mah_Jong[50]={
	"",
	"1M","2M","3M","4M","5M","6M","7M","8M","9M",
	"1P","2P","3P","4P","5P","6P","7P","8P","9P",
	"1S","2S","3S","4S","5S","6S","7S","8S","9S",
	"E","S","W","N","B","F","Z",
	"DOUBLE","REVERSE","PASS"
};
inline int Get(int i){
	return (i+3)%4+1;
}
inline void Input(){
	for(int i=1;i<=148;++i){
		cin>>Mahjong[i];
	}
}
int chow[3];
struct Person{
	int next,pres;
	int tot;
	int cnt[50];
	int f[50][5][2][3][3];
	inline int Dist(){
		memset(f,0x3f,sizeof(f));
		f[0][0][0][0][0]=0;
		int x=tot/3;
		for(int i=0;i<34;++i){
			for(int j=0;j<=x;++j){
				for(int k=0;k<=1;++k){
					for(int l=0;l<=2&&l+j<=x;++l){
						for(int g=0;g<=2&&l+j+g<=x;++g){
							if(f[i][j][k][l][g]<=20){
								for(int o=l+g;o<=4;++o){
									int s=f[i][j][k][l][g]+max(0,o-cnt[i+1]);
									int t=o-l-g;
									if(t>=3&&j+l+1<=x){
										f[i+1][j+l+1][k][g][t-3]=min(f[i+1][j+l+1][k][g][t-3],s);
									}
									if(t>=2&&!k){
										f[i+1][j+l][k+1][g][t-2]=min(f[i+1][j+l][k+1][g][t-2],s);
									}
									if(t<=2){
										f[i+1][j+l][k][g][t]=min(f[i+1][j+l][k][g][t],s);
									}
								}
							}
							if(i%9==0||i>=27) break;
						}
						if(i%9==0||i>=27) break;
					}
				}
			}
		}
		return f[34][x][1][0][0];
	}
	inline void AddCard(int s){
		++cnt[s];++tot;
	}
	inline void DelCard(int s){
		--cnt[s];--tot;
	}
	inline int DIST(){
		return Dist();
	}
	inline int Clac(){
		if(cnt[37]){return 37;}
		if(cnt[36]){return 36;}
		if(cnt[35]){return 35;}
		priority_queue<node>q;
		for(int i=1;i<=34;++i){
			if(!cnt[i]) continue;
			DelCard(i);
			q.push(node{i,DIST()});
			AddCard(i);
		}
		int s=q.top().id;
		return s;
	}
	inline void Pong(int s){
		DelCard(s);DelCard(s);
	}
	inline bool CheckPong(int s){
		if(cnt[s]<2) return 0;
		int oldDist=DIST();
		DelCard(s);DelCard(s);
		int newDist=DIST();
		AddCard(s);AddCard(s);
		if(oldDist<=newDist){
			return 0;
		}
		Pong(s);
		return 1;
	}
	inline void Chow(int s1,int s2,int s3){
		chow[0]=s1;chow[1]=s2;chow[2]=s3;
		sort(chow,chow+3);
		DelCard(s2);DelCard(s3);
	}
	inline bool CheckChow(int s){
		if(s>=28) return 0;
		int oldDist=DIST();
		int newDist;
		if(s==1||s==10||s==19){
			int s2=s+1,s3=s+2;
			if(!cnt[s2]||!cnt[s3]) return 0;
			DelCard(s2);DelCard(s3);
			newDist=DIST();
			AddCard(s2);AddCard(s3);
			if(oldDist<=newDist) return 0;
			Chow(s,s2,s3);
			return 1;
		}
		if(s==9||s==18||s==27){
			int s2=s-1,s3=s-2;
			if(!cnt[s2]||!cnt[s3]) return 0;
			DelCard(s2);DelCard(s3);
			newDist=DIST();
			AddCard(s2);AddCard(s3);
			if(oldDist<=newDist) return 0;
			Chow(s,s2,s3);
			return 1;
		}
		for(int i=0;i<3;++i){
			if((s==2||s==11||s==20)&&i==2) continue;
			if((s==8||s==17||s==26)&&i==0) continue;
			int s2=s+dx[i];
			int s3=s+dy[i];
			if(!cnt[s2]||!cnt[s3]) continue;
			DelCard(s2);DelCard(s3);
			newDist=DIST();
			AddCard(s2);AddCard(s3);
			if(oldDist<=newDist) continue;
			Chow(s,s2,s3);
			return 1;
		}
		return 0;
	}
	inline void Debug(int p){
		cout<<"Now,Player "<<People[p]<<" "<<"has these following MahJongs:\n";
		for(int i=1;i<=37;++i){
			for(int j=1;j<=cnt[i];++j){
				cout<<Mah_Jong[i]<<" ";
			}
		}
		cout<<"\n";
	}
}a[5];
inline void Reverse(){
	if(a[1].next==2){
		a[1].next=4;a[2].next=1;a[3].next=2;a[4].next=3;
		a[1].pres=2;a[2].pres=3;a[3].pres=4;a[4].pres=1;
	}
	else{
		a[1].next=2;a[2].next=3;a[3].next=4;a[4].next=1;
		a[1].pres=4;a[2].pres=1;a[3].pres=2;a[4].pres=3;
	}
}
inline void Init(){
	Reverse();
	level["PASS"]=37;level["REVERSE"]=36;level["DOUBLE"]=35;
	level["Z"]=34;level["F"]=33;level["B"]=32;level["N"]=31;level["W"]=30;level["S"]=29;level["E"]=28;
	level["9S"]=27;level["8S"]=26;level["7S"]=25;level["6S"]=24;level["5S"]=23;level["4S"]=22;level["3S"]=21;level["2S"]=20;level["1S"]=19;
	level["9P"]=18;level["8P"]=17;level["7P"]=16;level["6P"]=15;level["5P"]=14;level["4P"]=13;level["3P"]=12;level["2P"]=11;level["1P"]=10;
	level["9M"]=9;level["8M"]=8;level["7M"]=7;level["6M"]=6;level["5M"]=5;level["4M"]=4;level["3M"]=3;level["2M"]=2;level["1M"]=1;
}
inline void TakeUpCard(){
	for(int i=1;i<=52;++i){
		int p=Get(i);
		a[p].AddCard(level[Mahjong[i]]);
		cout<<People[p]<<" IN "<<Mahjong[i]<<"\n";
	}
	now=52;
}
inline void Playing(){
	bool flg=0;
	for(int i=1;now<148;i=a[i].next){
		if(!flg){
			cout<<People[i]<<" IN "<<Mahjong[++now]<<"\n";
			a[i].AddCard(level[Mahjong[now]]);
			if(a[i].DIST()==0){
//				a[i].Debug(i);
				cout<<People[i]<<" SELFDRAWN"<<"\n";
				cout<<People[i]<<" WIN"<<"\n";
				return;
			}
		}
//		a[i].Debug(i);
		flg=0;
		int s=a[i].Clac();
		a[i].DelCard(s);
		if(s==37){
			cout<<People[i]<<" OUT PASS "<<People[a[i].next]<<"\n";
			i=a[i].next;
			continue;
		}
		cout<<People[i]<<" OUT "<<Mah_Jong[s]<<"\n";
		if(s==36){
			Reverse();
			continue;
		}
		if(s==35){
			i=a[i].pres;
			continue;
		}
		for(int j=a[i].next;j!=i;j=a[j].next){
			if(i==j) continue;
			a[j].AddCard(s);
			if(a[j].DIST()==0){
				cout<<People[j]<<" RON"<<"\n";
				cout<<People[j]<<" WIN"<<"\n";
				return;
			}
			a[j].DelCard(s);
		}
		bool fl=0;
		for(int j=a[i].next;j!=i;j=a[j].next){
			if(a[j].CheckPong(s)){
				cout<<People[j]<<" PONG "<<Mah_Jong[s]<<" "<<Mah_Jong[s]<<" "<<Mah_Jong[s]<<"\n";
				i=a[j].pres;flg=1;
				fl=1;break;
			}
		}
		if(fl) continue;
		int j=a[i].next;
		if(a[j].CheckChow(s)){
			cout<<People[j]<<" CHOW "<<Mah_Jong[chow[0]]<<" "<<Mah_Jong[chow[1]]<<" "<<Mah_Jong[chow[2]]<<"\n";
			i=a[j].pres;
			flg=1;
			continue;
		}
	}
	cout<<"DRAW"<<"\n";
}
inline void solve(){
	Init();
	Input();
	TakeUpCard();
	Playing();
}

signed main(){
	int T=1;
	for(;T;--T) solve();
	return 0;
}
```
