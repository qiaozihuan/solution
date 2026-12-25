### [SDOI2016] 模式字符串题解

#### 正文

以下重复串表示模式串一直重复得到的串。

这种题看完题就知道考虑**点分治**。

若路径 $x\to rt\to y$ 满足，等价于 $x\to rt$ 是重复串的前缀且 $rt\to y$ 是重复串的后缀且长度和是模式串的倍数。

如果预处理出每个点出发的路径是前缀和后缀，那就很好做了。

如果每个点出发的路径是前缀和后缀的总数量太大了，我们只能换个方法做。

尝试证明总数量是一共可以接受的东西。

最坏的情况就是到达每个点都可以。

那对于 $x\to rt$ 和 $rt\to y$ 的个数都是 $siz_{rt}$，一共就是 $\sum siz_{rt}$，上限是 $n\log n$。

那就说明是可以的，假设求了出来。

把其中一种长度取模后存入一个桶中，枚举另一个，查询就可以了吧，总时间复杂度为 $O(n\log n)$。

那现在的问题就是如何处理出每个点出发的路径是前缀和后缀？

时间允许我们遍历到达的点，现在只需要判断即可。

直接上 hash 即可。

##### 代码

```cpp
#include<cstdio>
#include<vector>
#include<string>
#include<algorithm>
#include<unordered_map>
//#define int long long
//#define inf 0x3f3f3f3f
#define getchar getchar_unlocked
#define putchar putchar_unlocked
template<typename T>void read(T &x){
	x=0;bool f=0;char ch=getchar();
	for(;ch<'0'||ch>'9';ch=getchar())if(ch=='-')f=1;
	for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
	if(f)x=-x;
}
void write(char x){putchar(x);}
template<typename T>void write(T x){
	if(x<0)x=-x,putchar('-');
	char stk[14];int tot=0;
	do stk[++tot]=x%10+48,x/=10;while(x);
	for(;tot;tot--)putchar(stk[tot]); 
}
template<typename T,typename ...Args>void read(T &x,Args &...args){read(x);read(args...);}
template<typename T,typename ...Args>void write(T x,Args ...args){write(x);write(args...);}
template<typename T>T min(T x,T y){return x<y?x:y;}
template<typename T>T max(T x,T y){return x>y?x:y;}
const int maxn=1e6+4;const unsigned long long base=10007;
int T,n,m;char a[maxn],mode[maxn<<1];long long ans;
std::vector<int>E[maxn];unsigned long long pre[maxn],suf[maxn];
bool vis[maxn];int siz[maxn],dp[maxn],kl[maxn],rt;std::unordered_map<int,int>cnt;
void find(int x,int FA){
    siz[x]=1;
    for(int v:E[x])if(v!=FA&&!vis[v])find(v,x),siz[x]+=siz[v];
}
void get_rt(int x,int FA,int sum){
    siz[x]=1;dp[x]=0;
    for(int v:E[x])if(v!=FA&&!vis[v])get_rt(v,x,sum),siz[x]+=siz[v],dp[x]=max(dp[x],siz[v]);
    dp[x]=max(dp[x],sum-siz[x]);if(!rt||dp[x]<dp[rt])rt=x;
}
void dfs1(int x,int FA,unsigned long long tmp,int len){
	tmp=tmp*base+a[x];if(pre[len]==tmp)cnt[len%m]++;
	for(int v:E[x])if(v!=FA&&!vis[v])dfs1(v,x,tmp,len+1);
}
int dfs2(int x,int FA,unsigned long long tmp,int len){
	int tot=0;tmp=tmp*base+a[x];if(suf[len]==tmp)tot+=cnt[(m-len%m)%m];
	for(int v:E[x])if(v!=FA&&!vis[v])tot+=dfs2(v,x,tmp,len+1);
	return tot;
}
int calc(int x){cnt.clear();dfs1(x,0,0,0);return dfs2(x,0,0,1);}
int calc2(int x,int val){cnt.clear();dfs1(x,0,val,1);return dfs2(x,0,val,2);}
void solve(int x){
	ans+=calc(x);find(x,0);vis[x]=1;
	for(int v:E[x])if(!vis[v])kl[v]=siz[v];
	for(int v:E[x])if(!vis[v])ans-=calc2(v,a[x]),rt=0,get_rt(v,0,kl[v]),solve(rt);
}
signed main(){
	read(T);
	for(;T--;){
		read(n,m);scanf("%s",a+1);ans=rt=0;
		for(int i=1;i<=n;++i)E[i].clear(),vis[i]=0;
		for(int i=1;i<n;++i){int x,y;read(x,y);E[x].emplace_back(y);E[y].emplace_back(x);}
		scanf("%s",mode);unsigned long long tmp=1,sum=0;
		int op=(n/m+1)*m;
		for(int i=m;i<op;++i)mode[i]=mode[i%m];
		for(int i=0;i<op;++i)sum+=tmp*mode[i],tmp=tmp*base,pre[i]=sum;;tmp=1;sum=0;
		for(int i=op-1;i>=0;--i)sum+=tmp*mode[i],tmp=tmp*base,suf[op-i]=sum;
		get_rt(1,0,n);solve(rt);write(ans,'\n');
	}
	return 0;
}
```
