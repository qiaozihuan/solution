模拟赛遇到的小题目，建议降难度。

首先我们添加的括号必然合法，所以假设有一个形如 `()()()()` 的长度为 $n$ 的括号序列，在任意非括号间位置添加一个 `()` 都让答案增加 $1$，所以把这种括号视为单点。

称 $2$ 操作添加的括号为一次**收缩**，一次收缩内部形如 `()()()()` 的括号序列没有影响，对于序列外，则有把整个收缩设为一个括号，参与外面的计算。

收缩之间有嵌套，且嵌套总是一层接一层，左端点连续，右端点单调，离线下来，给每个操作赋一个合理的 $L_i,R_i$ 作为端点，记录端点所对应的值。用 $\text{set}$ 维护每一层收缩的右端点。答案与每一层收缩内的 `()` 数量相关，用 $\text{bit}$ 单点加区间查就好。

``` cpp

#include<bits/stdc++.h>
using namespace std;
const int N=6e5+5;
const int M=6e5;
const int St=300000;
typedef long long ll1;
namespace BIT{//散点区间和
	#define lowbit(x) (x&-x)
	int bit[N];
	void Add(int x,int y){for(;x>0&&x<=M;x+=lowbit(x))bit[x]+=y;}
	int qy(int x){int res=0;for(;x>0;x-=lowbit(x))res+=bit[x];return res;}
	int Qry(int l,int r){return qy(r)-qy(l-1);}
}
int n;
bool ison[N];
int Op[N],nxt[N];
int nl,nr;
int L[N],R[N];
int bel[N];
set<int>Rt;//收缩的右端点集合
set<int>::iterator it1,it2;
int cnt[N];//每层收缩的点数
void init(){
	scanf("%d",&n);
	nl=300001,nr=300000;
	L[0]=R[0]=++nr;
	nxt[0]=0,Op[0]=1;
	for(int i=1;i<=n;i++){
		nxt[i]=i;
		scanf("%d",&Op[i]);
		if(Op[i]==3){
			scanf("%d",&nxt[i]);
			nxt[i]=nxt[nxt[i]];
		}else{
			if(Op[i]==1)L[i]=R[i]=++nr;
			else L[i]=--nl,R[i]=++nr,bel[L[i]]=bel[R[i]]=i;
		}
	}
	L[n+1]=--nl,R[n+1]=++nr;
	ison[n+1]=1;
	Rt.insert(nr);
}
int lives=0;
ll1 Ans=0;
void ins1(int id){//插入单点
	ison[id]=1;
	int bl=bel[*Rt.upper_bound(L[id])];
	Ans+=(++cnt[bl]);
	BIT::Add(L[id],1);
	lives++;
}
void del1(int id){//删除单点
	ison[id]=0;
	int bl=bel[*Rt.upper_bound(L[id])];
	Ans-=(cnt[bl]--);
	BIT::Add(L[id],-1);
	lives--;
}
void ins2(int id){//插入收缩
	int l=L[id],r=R[id],Out=0;
	ison[id]=1;
	it1=it2=Rt.upper_bound(R[id]);
	Out=bel[*it2];
	cnt[id]=0;
	if(it1!=Rt.begin()){//内部是否有区间
		int In=bel[*(--it1)];
		l=R[In]+1;
		cnt[id]=1;//包含它的区间端点
	}
	cnt[id]+=BIT::Qry(l,r);//区间内有多少散点
	cnt[Out]-=cnt[id];
	cnt[Out]+=1;
	Ans-=(cnt[Out]-1)*cnt[id];
	Ans+=cnt[Out];
	Rt.insert(R[id]);
	lives++;
}
void del2(int id){//删除收缩
	int l=L[id],r=R[id],Out=0;
	ison[id]=0;
	it1=it2=Rt.lower_bound(R[id]);
	Out=bel[*(++it2)];
	cnt[id]=0;
	if(it1!=Rt.begin()){//内部是否有区间
		int In=bel[*(--it1)];
		l=R[In]+1;
		cnt[id]=1;//包含它的区间端点
	}
	cnt[id]+=BIT::Qry(l,r);//区间内有多少散点
	Ans+=cnt[id]*(cnt[Out]-1);
	Ans-=cnt[Out];
	cnt[Out]+=cnt[id]-1;
	Rt.erase(R[id]);
	cnt[id]=0;
	lives--;
}
void out(){
	if(!lives)printf("1\n");
	else printf("%lld\n",Ans);
}
void work(){
	ins1(0);
	for(int nw=1;nw<=n;nw++){
		if(Op[nw]==1){
			ins1(nw);
		}else if(Op[nw]==2){
			ins2(nw);
		}else{
			int tar=nxt[nw];
			if(!ison[tar]){//插入
				if(Op[tar]==1)ins1(tar);
				else ins2(tar);
			}else{//删除
				if(Op[tar]==1)del1(tar);
				else del2(tar);
			}
		}
		out();
	}
}
int main(){
	init();
	work();
	return 0;
}
/*
考虑去每一个新加括号方案的影响：

1.()
增加等同于(同一个收缩内数目+1) 的对数

2.收缩包含的一段，
其中的端点变成非法，
其本身的左端点变成合法。

答案增加 1，
减少它同收缩连续段的（长度-它的长度）*它的长度

其撤销同理，释放一个连续段，
答案减少 1，
增加它同收缩连续段的（长度-它的长度）*它的长度


由于一层嵌套必然发生奇偶变化，直接维护奇偶变化就可以了。
具体的就是对于一个找嵌套的
*/
/*
性质：
所有收缩的左端点都连续。
所以：每一层收缩必包含它的下一层收缩（或不存在）
为统计方便，在外层增加一个最大的收缩。
*/

```
