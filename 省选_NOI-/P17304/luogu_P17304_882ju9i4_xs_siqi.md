提供一个和题解区不太一样的做法。

首先我觉得这个题不是一个推式子题。个人认为题解区目前没有人讲清楚为什么 $1\leq u < v \leq n$ 后面直接变成 $1\leq u \leq v \leq n$。这并非巨佬的笔误，反而实打实对正确性有影响，但是没有一篇题解讲清楚为什么（赛时不会做，补题瞪着题解区草稿打了一个小时没想出来为什么）。我觉得讲不清楚的原因就在于，这个题不是一道推式子题，而是找到关键性质然后突破的。赛后官方题解就没有任何和推式子有关的内容。

---
首先做这个题要知道一个结论。若存在 $x \oplus y=z $，则有 $y \oplus z=x $，$x \oplus z=y $。

如果做这题之前不知道或者没想到这个结论的话恭喜你可以罚坐了。如果现在知道了可以再把题解关掉，再想想。

不妨设 $ \operatorname{lca}_{u \oplus v}(u,v)=x$，我们可以自然想到能否通过枚举 $x$，来寻找合法的 $u,v$。

那么怎么样的一组 $u,v$ 满足这个条件呢？若对于一个 $w$，它的三个不同子树分别包含 $u,v,u\oplus v$ 那么一定有 $\operatorname{lca}_{u\oplus v}(u,v)=x$。如果你和我一样想象能力很差，建议手玩一组数据试试。

但是这样我们要枚举 $u,v$，同时还要验证 $u\oplus v$ 是否合法。不仅代码写的复杂，时间复杂度也轻松爆。于是我们就开始想，是否有方法能减少它的限制呢？

前面我们提到 $x,y,z$ 如果存在一组异或关系，那么他们三个就是等价的。于是我们就可以很自然想到能否把 $u\oplus v$ 拿掉（所以前面才说你需要知道这个结论，不然肯定想不出来）。

我们尝试枚举只枚举 $u,v$。对于一个三元组 $(u,v,u\oplus v)$（以下结论强烈建议手玩再次验证，否则可能难以理解）：

- 若三个点在三个子树上，那么我们在枚举过程中会依次枚举到 $(u,v),(u,u\oplus v),(v,u\oplus v)$ 三组，总数为奇，对最后的异或和有贡献；
- 若三个点在两个子树上（也即一棵树上有两个节点，一棵树只有一个。）我们假设 $(u,v)$ 在子树一上，$u\oplus v$ 在子树二上。那么我们在枚举过程中会依次枚举到 $(u,u\oplus v),(v,u\oplus v)$，总数为偶，对最后的异或和无贡献；
- 若三个点在一个子树上，我们什么都不会枚举到。因为枚举是针对不同子树上的两个节点的。

所以我们可以发现只枚举 $u,v$ 是合理的。

---

接下来讲一下我和其他题解的不同点。

其他题解说取根节点为 $0$ 可以消掉一个式子，其实我有点没看懂（可能是因为我的做法不包含式子，所以很难看出来）。针对每个节点它的父亲当然也是一部分子树，换句话说这其实是一个无根树，难道不是用换根处理吗。

但是人家的代码确实也过了这么多组数据，我觉得大概率是我有一个关键点没想到。所以我就用码量换思维强度了。

不过我的方法可以很好地解释为什么 $1\leq u < v \leq n$ 为什么后面直接变成 $1\leq u \leq v \leq n$。

具体地说，虽然题目里要求 $u<v$，但是你无法比较 $u\oplus v$ 与 $v$ 的大小关系。然而根据前文我们发现 $u\oplus v$ 应当作为一个与 $u,v$ 无异的普通节点处理。因此会有点棘手。

但是我们可以换个角度想，我们把两者的 $\max$ 作为 $v$ 就可以了，没必要这么纠结于对应关系。

那么我们只剩下两者相等的情况没处理了。

如果有 $u\oplus v=v$，相当于我们只找到两个不同的节点，所以只会枚举到一组。接下来我们分析 $u\oplus v=v$ 的条件。

显然，当且仅当 $u=0$ 时，才会有 $u\oplus v=v$。所以我们找出 $0$ 号点在哪个子树，接下来这样处理：

- 若 $0$ 在一个子树上，那么另一个不同子树上的所有节点都有潜力作为 $v$，但是这样 $u\oplus v $ 和 $v$ 在一个子树上，所以我们手动加上一组，让它成为偶数，就没有贡献了；
- 若 $0$ 在一个子树上，那么根节点也有潜力作为 $v$，此时 $u\oplus v $ 也是根节点，符合题目要求。因为原来只枚举了 $1$ 组为奇数，有贡献，所以不需要操作（你加两组变成 $3$ 组更整齐也没事，反正只和奇偶性有关）；
- 若 $0$ 在根节点上，那么 $u\oplus v $ 一定不在根上，这个情况一定不合法，不统计（不过你不管这个问题也完全没事，$0$ 这个节点不管最后是奇数还是偶数，对异或和也完全没影响）。

---
思路讲完了，稍微再阐述一下写代码需要注意的点：

- 换根时，需要转移 $size$ 信息和子树是否包含 $0$ 节点的信息；

- 对于两个不同子树的贡献，需要用数学组合的知识推导贡献。

附代码：

```cpp
#include<bits/stdc++.h>
#define pb push_back
using namespace std;
const int maxn=2100005;
int t,n,siz[maxn];
bool flag0[maxn];//flag0 表示这个节点（含）的子树是否包含 0 
void read(int &x){
	x=0;char ch=getchar();
	while(ch<'0'||ch>'9')ch=getchar();
	while('0'<=ch&&ch<='9')x=x*10+ch-'0',ch=getchar();
	return ;
}
int fir[maxn],to[maxn<<1],nxt[maxn<<1],tot,cnt,ans;
vector<int> r[maxn];
void add(int x,int y){
	to[++tot]=y;
	nxt[tot]=fir[x];
	fir[x]=tot;
	return ;
}
void dfs1(int u,int fa){//统计 size 信息 
	siz[u]=1;
	for(int i=fir[u];i;i=nxt[i]){
		int v=to[i];
		if(v==fa)continue;
		dfs1(v,u);
		siz[u]+=siz[v];
	}
	return ;
}
void dfs2(int u,int fa){
	int p=0;
	for(int i=fir[u];i;i=nxt[i]){
		int v=to[i];
		r[u].pb(v);//父亲节点也是子树的一部分，时间复杂度最多 O(2n)（即边数） 
	}
	int l=r[u].size();
	int sum=siz[u]-1;
	for(int j=0;j<l;j++){
		sum-=siz[r[u][j]];
		if((siz[r[u][j]]&1)){
			(p+=siz[r[u][j]]*sum)%=2;
		}
		if(flag0[r[u][j]]){
			(p+=(siz[u]-1-siz[r[u][j]]))%=2;
		}
	}
	if(u)(p+=(siz[u]-1))%=2;//根节点为 0 无贡献 
	if(p&1)ans^=u;
	int du,dv,v,as=0;
	for(int j=0;j<l;j++){
		v=r[u][j];
		if(v==fa)continue;
		du=siz[u];
		dv=siz[v];
		siz[u]-=siz[v];//size，flag0 在换根时的处理与回溯 
		siz[v]=cnt;
		if(flag0[u])flag0[v]=1,as=1;
		dfs2(v,u);
		if(as)as=0,flag0[v]=0;
		siz[u]=du;
		siz[v]=dv;
	}
	return ;
}
int main(){
	read(t);
	while(t--){
		read(n);
		n=1<<n;
		for(int x,y,i=1;i<n;i++){
			read(x),read(y);
			add(x,y),add(y,x);
		}
		dfs1(0,-1);
		cnt=siz[0];
		flag0[0]=1;
		dfs2(0,-1);
		printf("%d\n",ans);
		cnt=ans=0;
		for(int i=0;i<n;i++){
			siz[i]=0;
			fir[i]=0;
			flag0[i]=0;
			r[i].clear();
		}
		tot=0;
	}
	return 0;
}
```
