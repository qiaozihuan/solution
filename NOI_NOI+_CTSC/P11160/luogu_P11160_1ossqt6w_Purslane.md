# Solution

没有思维含量的奶龙题。

显然，需要从低往高位维护 Trie 树。那么我们要实现以下几个操作：

1. 在 Trie 树中插入、删除一个数，以及在 Trie 树上匹配。（这是 Trie 树的基本功能）
2. 将 Trie 树某个子树内所有元素都加上 $v$。（因为对于操作 3，符合条件的数必定是 Trie 树上的一段区间）

考虑操作 2 如何实现。实际上，这种变换会被拆成两部分：

1. 整棵子树的平移。注意到子树内所有元素的**一定长度的后缀**全部相同，那么加上 $v$ 之后后缀还是相同，因此相当于将整棵子树平移过去。注意到原位置可能已经有元素了，所以要 Trie 树合并，不过不是重点。
2. 子树内部元素顺序调整。这里就可以直接记录为子树内所有元素加 tag，打上懒标记，及时 push_down 即可。

时空复杂度 $O(q \log V)$

```cpp
#include<bits/stdc++.h>
#define ui unsigned int
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5e5+10,MAXM=1.5e7+10;
int n,tot=1,s[MAXM][2],sze[MAXM],fa[MAXM];
ui tag[MAXM];
void push_down(int u) {
	tag[s[u][0]]+=(tag[u]>>1),tag[s[u][1]]+=((tag[u]+1)>>1);
	if(tag[u]&1) swap(s[u][0],s[u][1]); 
	return tag[u]=0,void();
}
void change_sze(int u,int dt) {
	while(u) sze[u]+=dt,u=fa[u];
	return ;	
}
void insert(ui v,int op) {
	int rt=1;
	sze[rt]+=op;
	ffor(i,0,31) {
		push_down(rt);
		int id=!!(v&(1ll<<i));
		if(!s[rt][id]) s[rt][id]=++tot,fa[tot]=rt;
		rt=s[rt][id],sze[rt]+=op;
	}
	return ;
}
int find_nd(ui v,int dep) {
	int rt=1;
	ffor(i,0,dep-1) {
		push_down(rt);
		int id=!!(v&(1ll<<i));
		if(!s[rt][id]) s[rt][id]=++tot,fa[tot]=rt;
		rt=s[rt][id];
	}
	return rt;
}
int merge(int u,int v) {
	if(!u||!v) return u|v;
	push_down(u),push_down(v),sze[u]+=sze[v];
	s[u][0]=merge(s[u][0],s[v][0]),s[u][1]=merge(s[u][1],s[v][1]);
	fa[s[u][0]]=fa[s[u][1]]=u;
	return u;
}
void PUSH_DOWN(int u) {
	if(fa[u]) PUSH_DOWN(fa[u]);
	push_down(u);
	return ; 
}
void change_father(int u,int v) {
	PUSH_DOWN(u),PUSH_DOWN(v);
	change_sze(fa[u],-sze[u]),change_sze(fa[v],sze[u]);
	if(u==s[fa[u]][0]) s[fa[u]][0]=0;
	else s[fa[u]][1]=0;
	int F=fa[v],op=(s[F][1]==v);
	s[F][op]=merge(u,v),fa[s[F][op]]=F;
	return ;
}
int search(ui x,int dep) {
	int rt=1;
	ffor(i,0,dep-1) {
		push_down(rt);
		int id=!!(x&(1ll<<i));
		if(!s[rt][id]) return 0;
		rt=s[rt][id];
	}
	return 1;
}
void update(int k,ui x,ui v) {
	if(!v) return ;
	if(!k) return tag[1]+=v,void();
	if(!search(x,k)) return ;
	ui nd=x&((1ll<<k)-1);
	int id=find_nd(x,k),nid=find_nd(x+v,k);
	tag[id]+=(nd+v)>>k;
	if(id==nid) return ;
	change_father(id,nid);
	return ;
}
int get_ans(ui x) {
	int rt=1;
	ffor(i,0,32) {
		push_down(rt);
		int id=!!(x&(1ll<<i));
		if(!s[rt][id]||!sze[s[rt][id]]) return i;
		rt=s[rt][id];
	}
	return 32;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) {
		int op;
		cin>>op;
		if(op==1) {
			ui x;
			cin>>x,insert(x,1);	
		}
		if(op==2) {
			ui x;
			cin>>x,insert(x,-1);	
		}
		if(op==3) {
			ui x,v;
			int	k;
			cin>>x>>k>>v;
			update(k,x,v);
		}
		if(op==4) {
			ui x;
			cin>>x;
			cout<<(1ll<<get_ans(x))<<'\n';	
		}
	}
	return 0;
}
```
