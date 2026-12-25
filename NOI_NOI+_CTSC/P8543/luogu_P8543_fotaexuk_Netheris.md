提供一个常数比较小的做法。

首先我们显然可以先对颜色进行分类，用单调栈可以对于每个数处理出两个量 $l_i$ 和 $r_i$，表示对于 $L$ 在 $[l_i,i]$ 且 $R$ 在 $[i,r_i]$ 中的一个区间 $[L,R]$，这个区间内所有颜色为 $c_i$ 的 $a$ 的最小值是 $a_i$。

其实我们的问题就是矩阵取 max，然后单点查询即可。

离线扫描线一下，就变成了在一个点做区间 max，然后在另一个点撤销此操作。

由于是单点查询，我们就不用懒标记，直接标记永久化，那么修改只会涉及到 $\log$ 个节点，写个线段树套 set 就行了。


但其实我们也可以用线段树分治，虽然依旧是两只 $\log$，跑得没堆快……

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=2e5+5,N=1e6+5;
int n,q;
int c[Maxn],a[Maxn];
vector<int>b[Maxn];
int ans[N];
struct Query{int id,l;};
vector<Query>Q[Maxn];
int stk[Maxn],len;
int l[Maxn],r[Maxn];
inline void calc(int k){
	for(int i:b[k]){
		while(len&&a[stk[len]]>=a[i]){
			r[stk[len]]=i-1;len--;
		}l[i]=stk[len]+1;
		stk[++len]=i;
	}while(len)r[stk[len--]]=n;
}
struct node{
	int l,r,val;
};
vector<node>tt[Maxn<<2];
void change(int x,int l,int r,int L,int R,node g){
	if(L<=l&&r<=R)return void(tt[x].push_back(g));
	int mid=l+r>>1;
	if(mid>=L)change(x<<1,l,mid,L,R,g);
	if(mid<R)change(x<<1|1,mid+1,r,L,R,g);
}
int t[Maxn<<2];
struct Node{int x,p;};
stack<Node>Stk;
void change(int x,int l,int r,int L,int R,int p){
	if(L<=l&&r<=R){if(t[x]<p)Stk.push({x,t[x]}),t[x]=p;return;}
	int mid=l+r>>1;
	if(mid>=L)change(x<<1,l,mid,L,R,p);
	if(mid<R)change(x<<1|1,mid+1,r,L,R,p);
}
int query(int x,int l,int r,int d){
	if(l==r)return t[x];
	int mid=l+r>>1;
	if(mid>=d)return max(t[x],query(x<<1,l,mid,d));
	return max(t[x],query(x<<1|1,mid+1,r,d));
}
void dfs(int x,int l,int r){
	int len=Stk.size();
	for(node g:tt[x])change(1,1,n,g.l,g.r,g.val);
	if(l==r){
		for(Query i:Q[l])ans[i.id]=query(1,1,n,i.l);
	}else{
		int mid=l+r>>1;
		dfs(x<<1,l,mid);dfs(x<<1|1,mid+1,r);
	}
	while(Stk.size()>len)t[Stk.top().x]=Stk.top().p,Stk.pop();
}
int main(){
	n=read();q=read();
	for(int i=1;i<=n;i++)c[i]=read(),b[c[i]].push_back(i);
	for(int i=1;i<=n;i++)a[i]=read();
	for(int i=1;i<=q;i++){
		int l=read(),r=read();
		Q[r].push_back({i,l});
	}for(int i=1;i<=n;i++)calc(i);
	for(int i=1;i<=n;i++)change(1,1,n,i,r[i],(node){l[i],i,a[i]});
	dfs(1,1,n);for(int i=1;i<=q;i++)printf("%d\n",ans[i]);
	return 0;
}

```
