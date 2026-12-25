人生第一道独立黑+黑题解！！！管理求过 QWQ。

本题思路不难想，但是卡空间，代码也难写，给到下位黑。

### 思路

首先我们考虑啥情况囚犯 $A$ 和 $B$ 的路径会冲突。

1.囚犯 $A$ 的路径包含囚犯 $B$。

2.囚犯 $A$ 与囚犯 $B$ 的路径有交集，并且他们俩相向而行。

发现还有一些猎奇的情况无法归纳成上面两点。那就反难则正（？），考虑什么情况下能行。

首先不难发现，如果 $A$ 的终点在 $B$ 的路径里面，或者 $A$ 的路径里面有 $B$ 的起点，那么需要先走 $B$ 再走 $A$。这样考虑的话，如果存在需要先走 $A$ 再走 $B$，并且先走 $B$ 再走 $A$ 两个约束条件，就不行了。这正好对应着图论中的环！

所以对于每个需要先走 $A$ 再走 $B$ 的约束条件，我们都连一条 $A\rightarrow B$ 的边，然后拓扑排序判个环，有环就不行，否则就行。

容易发现不存在其他的 $A,B$ 之间的关系，使得需要先走 $A$ 再走 $B$。

然后作为一个可以做黑的人，你一定发现这样建图是 $\mathcal{O}(n^2)$ 的，就算你用树剖把最短路径压缩成 $\mathcal{O}(\log n)$ 条重链，最坏也可能连 $\mathcal{O}(n^2)$ 条边。

诶，你都想到树剖了，直接套一个线段树优化建图不就没了吗？

### 代码细节

首先注意到空间一个 G，加上洛谷的评测机制是用多少算多少，直接开 $5\times 10^6$ 都没问题的。

然后你会发现你 MLE 的很彻底（正常写应该是 10tps），这是因为递归调用太大。

理论上直接把线段树改成非递归是可以的，但我们有更简单的做法。再树剖往上跳时，判断一下传的这两个节点是否满足祖先关系，如果是就只用跳一个。这样你的代码只会多十行左右，但是 10tps 变成了 AC。

还有就是尽量用链式前向星，不要用 vector 存图。

### 时间复杂度

树剖带个 $\log n$，线段树带个 $\log n$，最多 $n\log^2 n$ 条边，时间复杂度 $\mathcal{O}(n\log^2n)$。

::::success[AC code:]
```cpp
#include<bits/stdc++.h>
#define wef(i,l,r) for(int i=l;i<=r;i++)
#define few(i,r,l) for(int i=r;i>=l;i--)
#define re read()
#define pii pair<int,int>
#define endl putchar('\n')
using ll=long long;
using namespace std;
inline int read(){int x=0,f=1;char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-') f=-1;ch=getchar();}while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=getchar();return x*f;}
inline bool write(auto x,char fg=0){bool neg=0;if(x<0){neg=1;putchar('-');}static int sta[40];int top=0;do{sta[top++]=x%10;x/=10;}while(x);if(neg) while(top) putchar('0'-sta[--top]);	else while(top) putchar('0'+sta[--top]);if(fg) putchar(fg);return 0;}
const int N=120000+5;
const int NN=N*10+5;
const int MM=N*52+5;
int in[NN],nxt[MM],to[MM],head[NN],ec;
int fa[N],son[N],dep[N],siz[N],dfn[N],top[N];
int ls1[NN],rs1[NN],leaf1[N];
int ls2[NN],rs2[NN],leaf2[N];
int tree_head[N], tree_nxt[N*2], tree_to[N*2], tree_ec;
int n;
int st[N],ed[N];
inline void addEDGE(int x,int y){
	in[y]++;
	to[++ec]=y;
	nxt[ec]=head[x];
	head[x]=ec;
}
inline void add_tree_edge(int x,int y){
	tree_to[++tree_ec]=y;
	tree_nxt[tree_ec]=tree_head[x];
	tree_head[x]=tree_ec;
}
void dfs1(int x,int Fa){
	siz[x]=1;
	fa[x]=Fa;
	dep[x]=dep[Fa]+1;
	son[x]=0;
	int maxs=0;
	for(int e=tree_head[x];e;e=tree_nxt[e]){
		int y=tree_to[e];
		if(y==Fa) continue;
		dfs1(y,x);
		siz[x]+=siz[y];
		if(siz[y]>maxs){
			maxs=siz[y];
			son[x]=y;
		}
	}
}
int tim;
void dfs2(int x,int topf){
	dfn[x]=++tim;
	top[x]=topf;
	if(!son[x]) return;
	dfs2(son[x],topf);
	for(int e=tree_head[x];e;e=tree_nxt[e]){
		int y=tree_to[e];
		if(y==fa[x]||y==son[x]) continue;
		dfs2(y,y);
	}
}
int cnt,rt1;
void build1(int &p,int l,int r){
	p=++cnt;
	if(l==r){
		leaf1[l]=p;
		return;
	}
	int mid=l+r>>1;
	build1(ls1[p],l,mid);
	build1(rs1[p],mid+1,r);
	addEDGE(ls1[p],p);
	addEDGE(rs1[p],p);
}
void update1(int p,int l,int r,int L,int R,int k){
	if(r<L||R<l||R<L) return;
	if(L<=l&&r<=R){
		addEDGE(p,k);
		return;
	}
	int mid=l+r>>1;
	if(L<=mid) update1(ls1[p],l,mid,L,R,k);
	if(R>mid) update1(rs1[p],mid+1,r,L,R,k);
}
int rt2;
void build2(int &p,int l,int r){
	p=++cnt;
	if(l==r){
		leaf2[l]=p;
		return;
	}
	int mid=l+r>>1;
	build2(ls2[p],l,mid);
	build2(rs2[p],mid+1,r);
	addEDGE(p,ls2[p]);
	addEDGE(p,rs2[p]);
}
void update2(int p,int l,int r,int L,int R,int k){
	if(r<L||R<l||R<L) return;
	if(L<=l&&r<=R){
		addEDGE(k,p);
		return;
	}
	int mid=l+r>>1;
	if(L<=mid) update2(ls2[p],l,mid,L,R,k);
	if(R>mid) update2(rs2[p],mid+1,r,L,R,k);
}
inline int LCA(int x,int y){
    while(top[x]!=top[y]){
        if (dep[top[x]]<dep[top[y]]) swap(x,y);
        x=fa[top[x]];
    }
    return dep[x]<dep[y]?x:y;
}
void update_range(int x,int y,int k){
    if(dep[x]<dep[y]) swap(x,y);
    if(dfn[y]<=dfn[x]&&dfn[x]<=dfn[y]+siz[y]-1){
        x=fa[x];
        while(top[x]^top[y]){
            update1(rt1,1,n,dfn[top[x]],dfn[x],k);
            update2(rt2,1,n,dfn[top[x]],dfn[x],k);
            x=fa[top[x]];
        }
        update1(rt1,1,n,dfn[y]+1,dfn[x],k);
        update2(rt2,1,n,dfn[y]+1,dfn[x],k);
    }
	else{
        x=fa[x],y=fa[y];
        while(top[x]^top[y]){
            if(dep[top[x]]<dep[top[y]]) swap(x,y);
            update1(rt1,1,n,dfn[top[x]],dfn[x],k);
            update2(rt2,1,n,dfn[top[x]],dfn[x],k);
            x=fa[top[x]];
        }
        if(dfn[x]<dfn[y]) swap(x,y);
        update1(rt1,1,n,dfn[y],dfn[x],k);
        update2(rt2,1,n,dfn[y],dfn[x],k);
    }
}
inline bool toposort(){
	queue<int> q;
	wef(i,1,cnt) if(!in[i]) q.push(i);
	while(!q.empty()){
		int x=q.front(); q.pop();
		for(int e=head[x];e;e=nxt[e]){
			int y=to[e];
			in[y]--;
			if(!in[y]) q.push(y);
		}
	}
	wef(i,1,cnt){
		if(in[i]) return 0;
	}
	return 1;
}
inline void clearrr(int n){
    for(int i=1;i<=cnt;++i) head[i]=in[i]=0;
    for(int i=1;i<=ec;++i) nxt[i]=to[i]=0;
    for(int i=1;i<=n;++i){
        st[i]=ed[i]=0;
        tree_head[i]=0; 
    }
    for(int i=1;i<=tree_ec;++i) tree_nxt[i]=tree_to[i]=0;
    rt1=rt2=cnt=ec=tim=0;
    tree_ec=0;
}
int S[120005],T[120005],id[120005];
int main(){
	int Q=re;
	while(Q--){
		n=re;
		clearrr(n);
		wef(i,1,n-1){
			int x=re,y=re;
			add_tree_edge(x,y);
			add_tree_edge(y,x);
		}
		dfs1(1,0);
		dfs2(1,1);
		build1(rt1,1,n);
		build2(rt2,1,n);
		int m=re;
		wef(i,1,m){
			S[i]=re;
			T[i]=re;
			st[S[i]]=i;
			ed[T[i]]=i;
		}
		wef(i,1,m) id[i]=++cnt;
		wef(i,1,m){
			int s=S[i],t=T[i],u=id[i];
			addEDGE(leaf2[dfn[s]], u);
			addEDGE(u,leaf1[dfn[t]]);
			if(st[t]) addEDGE(u,id[st[t]]);
			if(ed[s]) addEDGE(id[ed[s]],u);
			update_range(s,t,u);
		}
		if(toposort()) cout<<"Yes\n";
		else cout<<"No\n";
	}
	return 0;
}
```
::::
