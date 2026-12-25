### 思路

首先容易发现对于两个人 $x,y$，若 $y$ 在某个场地比 $x$ 强且 $x$ 能赢，则 $y$ 也能赢。

考虑一个人能不能赢，首先如果有一个人 $x$ 在某个场地中最强，这人一定能赢，然后因为上面提到的结论，所以在某个场地中比 $x$ 强的人也能赢，以此类推，发现相当于找到一个最小的 $i$，使得每个人要么在三个场地中排名都小于等于 $i$，要么都大于 $i$。

转化一下，发现就是给你很多个区间，找到一个最小的的区间 $[1,i]$ 和别的区间要么 $[1,i]$ 包含这个区间，要么不交，只要找到了 $i$ 询问就是判一下这个人的随便一个场地的排名小于等于 $i$ 就能赢，修改就是改两个区间。

考虑怎么做呢，设 $f_i$ 表示左端点小于等于 $i$ 的区间数量，$g_i$ 表示右端点小于等于 $i$ 的区间数量，则 $f_i\ge g_i$，且一个 $i$ 符合条件的要求就是 $f_i=g_i$ 于是考虑线段树维护 $f_i-g_i$，那么只要找到第一个 $0$ 即可，直接线段树上二分就行了。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,pos[4][100010];struct seg{int l,r,mi,tag;}t[400010];
#define lson now<<1
#define rson now<<1|1
void build(int now,int l,int r){
	t[now]={l,r};if(l==r) return ;
	int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);
} 
void puttag(int now,int v){t[now].mi+=v;t[now].tag+=v;}
void pushdown(int now){if(!t[now].tag) return ;puttag(lson,t[now].tag);puttag(rson,t[now].tag);t[now].tag=0;}
void modify(int now,int l,int r,int v){
	if(l<=t[now].l&&t[now].r<=r){puttag(now,v);return ;}
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(l<=mid) modify(lson,l,r,v);if(mid<r) modify(rson,l,r,v);t[now].mi=min(t[lson].mi,t[rson].mi); 
}
void modify(int x,int v){
	int l=min({pos[1][x],pos[2][x],pos[3][x]}),r=max({pos[1][x],pos[2][x],pos[3][x]});
	modify(1,l,n,v);modify(1,r,n,-v);
}
int find(int now){
	if(t[now].mi) return -1;if(t[now].l==t[now].r) return t[now].l;
	pushdown(now);int res=find(lson);return ~res?res:find(rson);
}
signed main(){
	n=read();m=read();for(int i=1;i<=3;i++) for(int j=1;j<=n;j++) pos[i][read()]=j;
	build(1,1,n);for(int i=1;i<=n;i++) modify(i,1);
	while(m--){
		int opt=read();if(!(opt^1)){int x=read();cout<<(pos[1][x]<=find(1)?"DA\n":"NE\n");}
		else{int p=read(),x=read(),y=read();modify(x,-1);modify(y,-1);swap(pos[p][x],pos[p][y]);modify(x,1);modify(y,1);}
	}
	return 0;
}
```
