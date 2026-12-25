> 给定一个排列，你需要选出一个权值集合把它拿走使得剩余序列有序。
> 
> 你想让选出的集合大小最小，并在此基础上选出字典序第 $k$ 小的集合。
> 
> $n\le 10^5,k\le 10^{18}$。

首先说一下原题意如何转化成这个题意的。

他的操作说的很玄乎，但我们能明确两点：

- 若拿走这个集合后原序列无序，则最终一定无序，所以拿走之后原序列一定有序。

- 若拿走这个集合后原序列有序，则按照他的排序方式，最终一定有序。

如果觉得这两点不清晰的可以手模一下，还是很容易感性理解的。

这个集合的性质不大好，但其补集性质很好，是一个上升子序列。

集合大小最小就是最长上升子序列，集合字典序第 $k$ 小就是字典序第 $k$ 大的最长上升子序列。

那我们就来找这个东西。

考虑从前到后依次钦定最长上升子序列的每一位。

首先用树状数组求出每位开头的最长上升子序列长度及个数，树状数组每个节点需要记录子序列长度和个数，合并是朴素的。

然后我们从高到低枚举子序列长度，依次确定每位，具体的方式是把每个开头都挂到“对应的最长上升子序列的长度”上。

每个长度按照第一位权值降序枚举，找到 $k$ 了就确定下来。

然后每确定一位就把不可能作为后继的节点全部置成 $0$。

由于是从前往后确定，我们可以用一个指针来指向置成 $0$ 的最后一个位置，然后动指针。

这样看上去会有一些纰漏，比如说：枚举长度并不一定能保证下一位一定比这位大？

但由于你降序枚举长度，而题目又保证了存在这样的序列，所以下一位从高到低确定一定会找到合法解。

在实际的写法中，有一些需要注意的点：

- 发现如果按照确定每位“最长上升子序列长度及个数”的顺序来挂在长度上，下标一定是递减的，权值一定是递增的，所以不用排序，倒序枚举即可。

- 倒序枚举天然适合链式前向星，所以直接用链式前向星。

- 信息不可差分，要写后缀树状数组。

- 子序列个数理论上有 $2^n$ 个，所以我们不能直接加起来，要对一个很大的数取 $\min$。

Code（截至 $2023.10.25$ 最优解）：
```cpp
#include<bits/stdc++.h>
#define G(i,x) for(int i(start[x]);i;i=Next[i])
#define F(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define UF(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
using namespace std;typedef long long ll;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char *p1,*p2,buf[1<<21];
ll read() {
	ll s=0,w=0;char ch=gc();
	while(ch<'0'||ch>'9') w|=(ch=='-'),ch=gc();
	while(ch>='0'&&ch<='9') s=(s<<3)+(s<<1)+(ch^48),ch=gc();
	return w?-s:s;
} const int N=1e5+5;const ll inf=1e18;
ll k;int n,p[N],vis[N],ans,start[N],Next[N],cnt,v[N];
struct S {
	ll mx,c;
	S(ll mx=0,ll c=0):mx(mx),c(c) {}
	S operator+(S b) {
		return S(max(mx,b.mx),min(inf,c*(mx==max(mx,b.mx))+b.c*(b.mx==max(mx,b.mx))));
	}
	S operator+(ll u) {return S(mx+u,c);}
} c[N],g[N];
void mo(int x,S v) {
	for(;x;x&=x-1) c[x]=c[x]+v;
}
S q(int x) {
	S res;for(;x<=n+1;x+=x&-x) res=res+c[x];
	return res;
}
void add(int x,int y) {
	v[++cnt]=y;Next[cnt]=start[x];start[x]=cnt;
}
int main() {
	n=read();k=read();mo(n+1,S(0,1));
	F(i,1,n) p[i]=read();
	UF(i,n,1) {
		mo(p[i],g[i]=q(p[i])+1);
		add(g[i].mx,i);
	}
	int now=0;UF(x,q(1).mx,1) G(i,x) {
		if(k>g[v[i]].c) k-=g[v[i]].c;
		else {
			while(now<v[i]) g[++now]=S();
			vis[p[v[i]]]=1;
			break;
		}
	}
	F(i,1,n) ans+=!vis[i];
	printf("%d\n",ans);
	F(i,1,n) if(!vis[i]) printf("%d\n",i);
	return 0;
}
```
