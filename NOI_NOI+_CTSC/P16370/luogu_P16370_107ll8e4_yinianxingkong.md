被钦定讲题了所以在这里先写一份，主要讲思路。

---

考虑求最开始至少需要多少钱。

以买了一把新剑为子问题。$f_i$ 表示从第 $i$ 开始杀至少需要多少钱，从后往前转移。

如果知道下一次在哪里买剑，那就得砍中间所有的怪物，故剑必须不小于它们所有的生命值。相应的，可以获得它们所有的奖励。

于是写出转移方程：

$$
f_i=\min_{j=i+1}^{i+k}(\max(f_j-sum(i,j-1),0)+C(i,j-1))
$$

其中 $sum(l,r)$ 表示区间内怪物的奖励和，$C(l,r)$ 是砍死区间内所有怪物的剑的最小价格。

然后考虑如何维护这个东西。

---

第一个观察是如果手里有一把还能砍下一个怪物的剑，我就没必要买新的。

换句话说，$(i,i+k]$ 中除了 $i+k$ 都必须是**前缀最大值**才能考虑更新答案。

实现这个比较简单，用单调队列维护大小为 $k$ 的滑动窗口即可。

这时我们容易发现 $C(i,j-1)$ 的取值恰好是上一项前缀最值。故 $i$ 平移时单调队列里会变化的 $C(i,j-1)$ 只有一个队尾。

---

然后是要处理里面的 $\max$。

第二个观察是 $sum(i,j-1)$ 不减，所以可以暴力维护每个合法 $j$ 在 $\max$ 中取值从左边变成 $0$ 的时刻。

具体地，将所有数分为两份维护，一份在 $\max$ 里取左边，一份取 $0$。后者的最小值即 $C(i,j-1)$ 的最小值。

前者由于 $sum(i,j-1)$ 的变化量相等，可以全局打标记，同时维护 $f_j$ 的最小值判定即可。

以上内容可以用 `set` 实现，时间复杂度 $O(n\log n)$。

主播使用了三个 `set`，实现得不太好，不推荐借鉴。

::::info[代码]
```cpp
namespace TYX_YNXK{
	#define il inline
	#define vd void
	#define bl bool
	#define ll long long
	#define ull unsigned ll
	#define db double
	#define ldb long db
	#define pii pair<int,int>
	#define fi first
	#define se second
	#define MP make_pair
	#define pb push_back
	#define N 500005
	#define INF
	#define DEBUG cerr<<"\tfurina begin:\n"
	#define END cerr<<"\tyanami end.\n"
	#define c ch=getchar()
	il unsigned read(){
		unsigned x=0;char c;
		for(;ch<48||ch>57;c);
		for(;ch>47&&ch<58;c)x=(x<<3)+(x<<1)+(ch^48);
		return x;
	}
	#undef c
	int n,m,k,W,A[N],q[N],head,tail,st[19][N];ll pre[N],f[N],tf[N],X[N];bl ty[N];
	struct osu{int x,c;bl operator<(const osu&b)const{return x<b.x;}}s[N];int top;
	il int RMQ(int l,int r){int d=__lg(r-l+1);return max(st[d][l],st[d][r-(1<<d)+1]);}
	il int getI(int l,int r){
		int v=RMQ(l,r);
		return lower_bound(s+1,s+1+m,(osu){v,0})-s;
	}
	set<pair<ll,int> >FS;multiset<ll>FA;ll dlt;
	multiset<ll>TA;
	signed main(){
		n=read(),m=read(),k=read(),W=read();
		for(int i=1;i<=n;i++)A[i]=read(),st[0][i]=A[i],pre[i]=pre[i-1]+read();
		for(int j=1;(1<<j)<=n;j++)for(int i=1;i+(1<<j)-1<=n;i++)st[j][i]=max(st[j-1][i],st[j-1][i+(1<<j-1)]);
		for(int i=1;i<=m;i++)s[i].x=read(),s[i].c=read();
		sort(s+1,s+1+m,[&](osu a,osu b){return a.x<b.x;});
		for(int i=1;i<=m;i++){
			while(top&&s[top].c>=s[i].c)--top;
			s[++top]=s[i];
		}m=top;
		for(int i=1;i<=n;i++)if(A[i]>s[m].x)return puts("No"),0;
		f[n+1]=0,head=1,tail=0;
		for(int i=n;i;i--){
			if(i+k>n)f[i]=s[getI(i,n)].c;
			else f[i]=max(f[i+k]-(pre[i+k-1]-pre[i-1]),0ll)+s[getI(i,i+k-1)].c;
			while(head<=tail&&q[head]-i>=k){
				int x=q[head++];
				if(ty[x])FS.erase(MP(tf[x],x)),FA.erase(FA.find(tf[x]+X[x]));
				else TA.erase(TA.find(X[x]));
			}
			while(head<=tail&&A[q[tail]]<=A[i]){
				int x=q[tail--];
				if(ty[x])FS.erase(MP(tf[x],x)),FA.erase(FA.find(tf[x]+X[x]));
				else TA.erase(TA.find(X[x]));
			}
			while(!FS.empty()&&FS.begin()->fi<=dlt+(pre[i]-pre[i-1])){
				int x=FS.begin()->se;FS.erase(FS.begin());
				FA.erase(FA.find(tf[x]+X[x])),ty[x]=0,TA.insert(X[x]);
			}
			dlt+=pre[i]-pre[i-1];
			if(head<=tail){
				int x=q[tail];
				if(ty[x])FS.erase(MP(tf[x],x)),FA.erase(FA.find(tf[x]+X[x]));
				else TA.erase(TA.find(X[x]));
				X[x]=s[getI(i,i)].c;
				if(ty[x])FS.insert(MP(tf[x],x)),FA.insert(tf[x]+X[x]);
				else TA.insert(X[x]);
			}
			if(!FA.empty())f[i]=min(f[i],*FA.begin()-dlt);
			if(!TA.empty())f[i]=min(f[i],*TA.begin());
			ty[i]=1,tf[i]=f[i]+dlt,FS.insert(MP(tf[i],i)),FA.insert(tf[i]+X[i]);
			q[++tail]=i;
		}
		if(f[1]>W)puts("No");
		else puts("Yes");
		return 0;
	}
}
```
::::
