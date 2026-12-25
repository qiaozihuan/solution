一道神仙整体二分题。  

# 做法  

每次询问会禁用 $[l,r]$ 之间的边，也就是说只能用 $[1,l-1]\cup [r+1,n]$ 之间的边。  
感觉这个看起来不太好搞，我们可以把边复制一遍，这样我们就可以看作是只能用 $[r+1,l+m-1]$ 之间的边。  

考虑暴力怎么做。  
首先一张图不存在奇环的充要条件是该图为二分图，而判断图是否为二分图可以用扩展域并查集解决。  
也就是说我们对于每次询问，把 $[r+1,l+m-1]$ 之间的边加入并查集中，判断即可。  
这样子时间复杂度是 $O(m^2)$ 的，期望得分 $14$ 分。  

我们思考部分分，可以发现如果左端点 $l$ 是固定的，可以通过二分求出最靠右的 $r$，使得 $[l,r]$ 之间的边组成二分图。我们记这个位置为 $f_l$。  
对于部分分我们可以二分求解每个 $f_l$，期望得分 $49$ 分。  

接下来我们很容易从分别二分求解想到一起二分求解——整体二分。  
具体而言，整体二分 $(l,r,L,R)$，其中 $[l,r]$ 是值域，$[L,R]$ 是操作域。  
我们令 $mid\gets \lfloor \frac{L+R}{2}\rfloor$，求出 $f_{mid}$，然后分成 $(l,f_{mid},L,mid-1)$ 和 $(f_{mid},r,mid+1,R)$ 两个子问题。  
不过发现一个问题，如果我们每次都是暴力判断二分图，时间复杂度是 $O(n^2\log^2 n)$ 的，显然过不去。  
考虑使用可撤销并查集，然后在整体二分 $(l,r,L,R)$ 时保留重复的区间 $[R,l]$ 即可。  
时间复杂度 $O(n\log^2n)$，期望得分 $100$ 分。  

# 代码  
```cpp
#include <bits/stdc++.h>
using namespace std;
#define per(i,a,b) for(int i=(a);i<=(b);i++)
#define rep(i,b,a) for(int i=(b);i>=(a);i--)
const int N=4e5+5;
struct edge{
	int u,v,tm;
}e[N];
int n,m,q,ti;
int fg[N];
int fa[N],siz[N];
stack <edge> st;
int find(int x){
	return x==fa[x]?x:find(fa[x]);
}
void join(int x,int y){
	x=find(x);y=find(y);
	if(x==y) return;
	if(siz[x]>siz[y]) swap(x,y);
	fa[x]=y;siz[y]+=siz[x];
	st.push({x,y,ti});
}
bool merge(edge tp){
	ti++;
	int fx=find(tp.u),fy=find(tp.v);
	if(fx==fy) return 1;
	join(fx,tp.v+n);join(fy,tp.u+n);
	return 0;
}
void split(){
	for(edge tp;!st.empty()&&st.top().tm==ti;st.pop()){
		tp=st.top();
		fa[tp.u]=tp.u;
		siz[tp.v]-=siz[tp.u];
	}
	ti--;
}
void solve(int l,int r,int L,int R){
	if(l>r||L>R) return;
	if(l==r){
		per(i,L,R) fg[i]=l;
		return;
	}
	int p,mid=(L+R)>>1;
	for(p=mid;p<=r;p++){
		if(p==R+1) p=max(p,l);
		if(merge(e[p])) break;
	}
	fg[mid]=p;
	for(;p>=max(l,mid);p--){
		if(p==l-1) p=min(p,R);
		split();
	}
	solve(l,fg[mid],L,mid-1);
	per(i,mid,min(R,l-1)) split();
	per(i,max(R+1,l),fg[mid]-1) merge(e[i]);
	solve(fg[mid],r,mid+1,R);
	per(i,max(R+1,l),fg[mid]-1) split();
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1,u,v;i<=m;i++){
		cin>>u>>v;
		e[i]=e[i+m]={u,v,i};
	}
	e[m*2+1]={1,1,m+1};
	iota(fa+1,fa+n*2+1,1);
	fill(siz+1,siz+n*2+1,1);
	solve(1,m*2+1,1,m+1);
	for(int i=1,l,r;i<=q;i++){
		cin>>l>>r;
		cout<<(fg[r+1]<=l+m-1?"YES\n":"NO\n");
	}
	return 0;
}
```
