奶龙。

### 思路

我们观察数据范围，发现 $0\le t<m$，所以有用的 $t$ 只有 $n$ 个，维护答案是简单的，线段树即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int T,n,m,a[200010];struct seg{int l,r,L,R,res;}t[8000010];
#define lson now<<1
#define rson now<<1|1
void pushup(int now){
	t[now].L=(t[rson].L==a[t[rson].l]&&a[t[rson].l]-a[t[lson].r]<=1?t[lson].L:t[rson].L);
	t[now].R=(t[lson].R==a[t[lson].r]&&a[t[rson].l]-a[t[lson].r]<=1?t[rson].R:t[lson].R);
	t[now].res=max({t[lson].res,t[rson].res,(a[t[rson].l]-a[t[lson].r]<=1)*(t[rson].R-t[lson].L+1)}); 
}
void build(int now,int l,int r){
	t[now]={l,r};if(l==r){t[now].L=t[now].R=a[l];t[now].res=1;return ;}
	int mid=(t[now].l+t[now].r)>>1;build(lson,l,mid);build(rson,mid+1,r);pushup(now);
}
void modify(int now,int x){
	if(t[now].l==t[now].r){t[now].L=t[now].R=a[x];return ;}
	int mid=(t[now].l+t[now].r)>>1;if(x<=mid) modify(lson,x);else modify(rson,x);pushup(now);
}
void solve(){
	n=read();m=read();map<int,vector<int>>T;for(int i=1;i<=n;i++){a[i]=read();if(a[i]%m) T[m-a[i]%m].push_back(i);a[i]/=m;}build(1,1,n);
	int A=t[1].res,B=0;for(auto i:T){
		for(auto j:i.second) a[j]++,modify(1,j);
		if(t[1].res>A) A=t[1].res,B=i.first;
	}cout<<A<<' '<<B<<'\n';
}
signed main(){
	T=read();while(T--) solve();
    return 0;
}
```
