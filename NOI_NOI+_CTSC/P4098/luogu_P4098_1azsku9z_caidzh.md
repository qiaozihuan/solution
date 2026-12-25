蒟蒻第一次自己想出可持久化数据结构的题，写篇题解。

其实不是什么难题辣！

### $Sol.1$ 暴力枚举

复杂度爆炸，算了不讲了

### $Sol.2$ 考虑枚举$k$

一个数想要成为答案中的$k$，它必须满足是这个区间的次大值

如果搞出了这个区间，只要用可持久化$trie$就可以完成任务了

现在考虑怎么搞出这个次大值为$k$的区间：

可以这样想：这个区间到底怎样才最优呢？

当然是越长越优啊！越长就有更多的选择，且这个区间一定包含了含最优值的小的区间

现在考虑从$k$这个点向外扩展，扩展的越远越好。

设$L_1$与$L_2$是离这个点第一近与第二近的比它大的点，$R$类似

根据这个想到了什么，链表维护啊！

求出了$L$与$R$后，考虑怎么用这些变量凑出这个最优的区间：经过一通乱搞与论证后，我们得到这两个区间：$(L_2[i],R[i])$与$(L[i],R_2[i])$（两端取不到）

实际上我们是把四个区间化为这两个区间的，因为区间之间有包含关系，可以自己推一下

于是这题就做完了
```
#include<iostream>
#include<cstdio>
#include<cstring>
#include<cmath>
#include<algorithm>
#include<queue>
#include<map>
#define INF 2147483647
#define LLINF 9223372036854775807
#define LL long long
#define xyx AKIOI
#define Dilute AKIOI
#define Chtholly_Tree AKIOI
#define time_interspace AKIOI
using namespace std;
int inline read(){
    int num=0,neg=1;char c=getchar();
    while(!isdigit(c)){if(c=='-')neg=-1;c=getchar();}
    while(isdigit(c)){num=(num<<3)+(num<<1)+c-'0';c=getchar();}
    return num*neg;
}
map<int,int>m;
int n,a[50010],b[50010],l[50010],r[50010],ans,flag;
int L[50010],R[50010],L2[50010],R2[50010];
void Pre(){
	for(int i=1;i<=n;i++){
		int id=m[b[i]];if(i==n)flag=id;
		L[id]=l[id];L2[id]=l[l[id]];R[id]=r[id];R2[id]=r[r[id]];
		r[l[id]]=r[id];l[r[id]]=l[id];
	}
}
int rt[50010],ch[50010*32][2],num[50010*32],cnt;
void insert(int now,int pre,int x){
	for(int i=30;i>=0;i--){
		int k=(x>>i)&1;
		ch[now][!k]=ch[pre][!k];ch[now][k]=++cnt;
		num[ch[now][k]]=num[ch[pre][k]]+1;now=ch[now][k];pre=ch[pre][k];
	}
}
int Query(int l,int r,int x){
	int ans=0;
	for(int i=30;i>=0;i--){
		int k=(x>>i)&1;
		if(num[ch[r][!k]]>num[ch[l][!k]])ans+=(1<<i),l=ch[l][!k],r=ch[r][!k];
		else l=ch[l][k],r=ch[r][k];
	}return ans;
}
int main()
{
	n=read();r[n+1]=n+1;
	for(int i=1;i<=n;i++)b[i]=a[i]=read(),m[a[i]]=i,l[i]=i-1,r[i]=i+1;
	sort(b+1,b+n+1);Pre();
	rt[0]=++cnt;insert(rt[0],0,0);
	for(int i=1;i<=n;i++){rt[i]=++cnt;insert(rt[i],rt[i-1],a[i]);}
	for(int i=1;i<=n;i++){
		//求L2[i]+1->R[i]-1与L[i]+1->R2[i]-1的极值 
		if(i==flag)continue;
		int nowl=L2[i]+1,nowr=R[i]-1,x=a[i];
		if(nowl-1<0)nowl=1;
		ans=max(ans,Query(rt[nowl-1],rt[nowr],x));
		nowl=L[i]+1,nowr=R2[i]-1,x=a[i];
		if(nowl-1<0)nowl=1;
		ans=max(ans,Query(rt[nowl-1],rt[nowr],x));
	}cout<<ans;
	return 0;
}
```
