对于禁用每段区间 $[l,r]$ 我们可以看成只能使用 $[1,l-1] \cup [r+1,m]$ 这里面的边，然后我们可以将边复制两遍，这样我们就可以将它看作只是用区间 $[r+1,l-1+m]$ 中的边。

我们考虑暴力该怎么做，就是可以对于每个左端点 $i$ 我们二分一下最后一个位置 $j$，使得 $[i,j]$ 之间的边组成二分图。判断二分图的方法就是可以用并查集维护的，就是将一个点拆成两个点 $x,x+n$，每次将合并 $u,v$ 的时候就只用合并 $(u,v+n),(v,u+n)$，如果 $u,v$ 在同一个集合中那么合并之后就是有奇环的。

然后我们记 $f_i$ 表示二分的最后一个位置。然后不难发现 $f_i$ 是满足单调性的。所以我们可以考虑整体二分，然后将并查集改成可撤销的并查集的。

然后你可能会发现代码跑的很慢，我们可以在整体二分 $[l,r,L,R]$ 的时候保留重复要算的区间 $[r,L]$ 就行了，这样能快很多。

时间复杂度是 $O(n\log^2 n)$，如果用 LCT 似乎可以得到一只 $\log$ 的代码。

## Code
```cpp
#include<bits/stdc++.h>
#define ls(x) ((x)*2)
#define rs(x) ((x)*2+1)
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
const int N=4e5+5,base=999983,Mod=998244353;
char buf[(1<<21)+5],*p1,*p2;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline void chmx(int &x,int y){(x<y)&&(x=y);}
inline void chmn(int &x,int y){(x>y)&&(x=y);}
inline void Add(int &x,int y){(x=x+y+Mod)%=Mod;}
inline int read(){
	int f=0,x=0;
	char ch=getchar();
	while(!isdigit(ch)){f|=(ch=='-');ch=getchar();}
	while(isdigit(ch)){x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
	return f?-x:x;
}
void print(int n){
    if(n<0){
        putchar('-');
        n*=-1;
    }
    if(n>9) print(n/10);
    putchar(n%10+'0');
}
int n,m,Q;
int s[N];
int fa[N],siz[N]; 
int u[N],v[N],ans[N];
inline int find(int x){while(fa[x]!=x)x=fa[x];return x;}
stack<tuple<int,int,int> >q;
	int tot;
	inline void merge(int x,int y){
	    y=find(y);
	    if(x==y) return;
	    if(siz[x]>siz[y]) swap(x,y);
	    fa[x]=y;siz[y]+=siz[x];
	    q.push(make_tuple(x,y,tot));
	}
	inline int Mer(int x,int y){
		++tot;
		int X=find(x),Y=find(y);
		if(X==Y) return 1;
		merge(X,y+n);merge(Y,x+n);
		return 0;
	}
	inline void POP(){
		while(q.size()&&get<2>(q.top())==tot){
			fa[get<0>(q.top())]=get<0>(q.top());
			siz[get<1>(q.top())]-=siz[get<0>(q.top())];
			q.pop();
		}
		tot--;
	}
void solve(int l,int r,int L,int R){
	if(l>r||L>R) return;
	if(L==R){For(i,l,r) ans[i]=L;return;}
	int mid=(l+r)>>1,p=R;
	For(i,mid,R){
		if(i>=r+1&&i<L) i=L;
		if(Mer(u[i],v[i])) {p=i;break;}
	} 
	ans[mid]=p;
	Rof(i,p,max(L,mid)){
		if(i>=r+1&&i<L) i=r;
		POP();
	}
	solve(l,mid-1,L,ans[mid]);For(i,mid,min(r,L-1)) POP();
	For(i,max(r+1,L),ans[mid]-1) Mer(u[i],v[i]);
    solve(mid+1,r,ans[mid],R);For(i,max(r+1,L),ans[mid]-1) POP();

}
signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	n=read(),m=read(),Q=read();
	For(i,1,n*2) fa[i]=i,siz[i]=1;
	For(i,1,m) u[i]=u[i+m]=read(),v[i]=v[i+m]=read();
	u[m*2+1]=v[m*2+1]=1;
	solve(1,m+1,1,m*2+1);
//	For(i,1,m) printf("%lld ",ans[i]);
//	puts("");
	while(Q--){
		int l=read(),r=read();
		if(ans[r+1]<=m+l-1){puts("YES");}
		else puts("NO");
	}
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}

```
