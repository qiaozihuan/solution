LCT 维护生成树。

类似于最小生成树，我们这题对边权排序，然后从小到大扫。每次遇到一条边，如果成环则断掉链上边权最小的边，然后加入这条边。这样可以保证当前边在生成树内，且此前的边尽可能的大。我们发现直接做就做完了。

动态树操作用 LCT 维护，判断当前边权极差用 multiset 维护，时间复杂度 $O(m\log n)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
#define MAXN 50005
#define MAXM 200005
int n,m;
struct Edge{
	int u,v,w;
}e[MAXM];
struct Ans{
	int min,pos;
	Ans(int min=2147483647,int pos=-1):min(min),pos(pos){}
};
Ans operator +(Ans x,Ans y){
	return x.min<y.min?x:y;
}
#define ls son[0]
#define rs son[1]
struct Node{
	int son[2],fa,val;
	Ans ans;
	bool rev;
}tr[MAXN+MAXM];
bool dir(int x){
	return tr[tr[x].fa].rs==x;
}
bool isroot(int x){
	return tr[tr[x].fa].ls!=x&&tr[tr[x].fa].rs!=x;
}
void pushup(int x){
	tr[x].ans=Ans(tr[x].val,x)+tr[tr[x].ls].ans+tr[tr[x].rs].ans;
}
void rev(int x){
	if(!x) return ;
	swap(tr[x].ls,tr[x].rs);
	tr[x].rev^=1;
}
void pushdown(int x){
	if(tr[x].rev){
		rev(tr[x].ls);
		rev(tr[x].rs);
		tr[x].rev=0;
	}
}
void pushall(int x){
	if(!isroot(x)) pushall(tr[x].fa);
	pushdown(x);
}
void rotate(int x){
	int y=tr[x].fa,z=tr[y].fa;
	bool r=dir(x);
	if(!isroot(y)) tr[z].son[dir(y)]=x;
	tr[y].son[r]=tr[x].son[!r];
	tr[x].son[!r]=y;
	if(tr[y].son[r]) tr[tr[y].son[r]].fa=y;
	tr[y].fa=x;
	tr[x].fa=z;
	pushup(y);
	pushup(x);
}
void splay(int x){
	pushall(x);
	while(!isroot(x)){
		int y=tr[x].fa;
		if(!isroot(y)){
			rotate(dir(x)==dir(y)?y:x);
		}
		rotate(x);
	}
}
void access(int x){
	int y=0;
	while(x){
		splay(x);
		tr[x].rs=y;
		pushup(x);
		y=x;
		x=tr[x].fa;
	}
}
void makeroot(int x){
	access(x);
	splay(x);
	rev(x);
}
int findroot(int x){
	access(x);
	splay(x);
	pushdown(x);
	while(tr[x].ls){
		x=tr[x].ls;
		pushdown(x);
	}
	splay(x);
	return x;
}
void split(int x,int y){
	makeroot(x);
	access(y);
	splay(y);
}
void link(int x,int y){
	makeroot(x);
	tr[x].fa=y;
}
void cut(int x,int y){
	makeroot(x);
	findroot(y);
	tr[x].rs=tr[y].fa=0;
	pushup(x);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	For(i,1,m){
		cin>>e[i].u>>e[i].v>>e[i].w;
	}
	sort(e+1,e+m+1,[&](Edge x,Edge y){
		return x.w<y.w;
	});
	For(i,0,n){
		tr[i].val=2147483647;
		pushup(i);
	}
	For(i,1,m){
		tr[n+i].val=e[i].w;
		pushup(n+i);
	}
	multiset<int> s;
	int ans=2147483647;
	For(i,1,m){
		auto [u,v,w]=e[i];
		if(u==v) continue;
		if(findroot(u)==findroot(v)){
			split(u,v);
			int p=tr[v].ans.pos-n;
			s.erase(s.find(e[p].w));
			cut(e[p].u,p+n);
			cut(e[p].v,p+n);
		}
		link(e[i].u,i+n);
		link(e[i].v,i+n);
		s.insert(e[i].w);
		if((int)s.size()==n-1){
			ans=min(ans,*s.rbegin()-*s.begin());
		}
	}
	cout<<ans<<endl;
	return 0;
}
```
:::
