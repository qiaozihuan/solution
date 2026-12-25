套路这一块。

### 思路

另 $p_i$ 表示 $i$ 所在 $1$ 的连续段的左端点的历史最小值，那么答案等于 $\sum\limits_{i=1}^{n}i-p_i+1$，于是我们只要维护 $p_i$ 即可。

这个是简单的，每次区间赋成 $1$ 时找到 $l$ 所在的 $1$ 连续段，设为 $[L,R]$，只要让其中的 $p_i$ 和 $L$ 取 $\min$，上个吉司机线段树即可，维护 $1$ 的连续段还是可以上个线段树，然后做完了。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
// #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin)),p1==p2?EOF:*p1++)
// char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m;string s;
struct SegtreeA{
	struct seg{int l,r,L,R,tag;}t[1200010];
	#define lson now<<1
	#define rson now<<1|1
	void pushup(int now){
		t[now].L=t[lson].L+(t[lson].L==t[lson].r-t[lson].l+1)*t[rson].L;
		t[now].R=t[rson].R+(t[rson].R==t[rson].r-t[rson].l+1)*t[lson].R;
	}
	void build(int now,int l,int r){
		t[now]={l,r};t[now].tag=-1;if(l==r){t[now].L=t[now].R=s[l]-'0';return ;}
		int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);pushup(now);
	}
	void puttag(int now,int v){t[now].L=t[now].R=v*(t[now].r-t[now].l+1);t[now].tag=v;}
	void pushdown(int now){if(!~t[now].tag) return ;puttag(lson,t[now].tag);puttag(rson,t[now].tag);t[now].tag=-1;}
	void modify(int now,int l,int r,int v){
		if(l<=t[now].l&&t[now].r<=r){puttag(now,v);return ;}
		pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(l<=mid) modify(lson,l,r,v);if(mid<r) modify(rson,l,r,v);pushup(now);
	}
	int Ql(int now,int l,int r){
		if(l<=t[now].l&&t[now].r<=r) return t[now].L;
		pushdown(now);int mid=(t[now].l+t[now].r)>>1,res=0;if(l<=mid) res+=Ql(lson,l,r);if(mid<r&&res==max(mid-l+1,0ll)) res+=Ql(rson,l,r);return res;
	}
	int Qr(int now,int l,int r){
		if(l<=t[now].l&&t[now].r<=r) return t[now].R;
		pushdown(now);int mid=(t[now].l+t[now].r)>>1,res=0;if(mid<r) res+=Qr(rson,l,r);if(l<=mid&&res==max(r-mid,0ll)) res+=Qr(lson,l,r);return res;
	}
}A;
struct SegtreeB{
	struct seg{int l,r,mx,cnt,_mx,sum,tag;}t[1200010];
	#define lson now<<1
	#define rson now<<1|1
	void pushup(int now){
		t[now].mx=max(t[lson].mx,t[rson].mx);t[now].cnt=(t[lson].mx>=t[rson].mx)*t[lson].cnt+(t[lson].mx<=t[rson].mx)*t[rson].cnt;t[now].sum=t[lson].sum+t[rson].sum;
		if(t[lson].mx>t[rson].mx) t[now]._mx=max(t[rson].mx,t[lson]._mx);else if(t[lson].mx==t[rson].mx) t[now]._mx=max(t[lson]._mx,t[rson]._mx);else t[now]._mx=max(t[lson].mx,t[rson]._mx);
	}
	void build(int now,int l,int r){
		t[now]={l,r};if(l==r){t[now].mx=l+1;t[now].cnt=1;t[now]._mx=-1e9;return ;}
		int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);pushup(now);
	}
	void puttag(int now,int v){if(t[now].mx<=v) return ;t[now].sum+=(t[now].mx-v)*t[now].cnt;t[now].mx=t[now].tag=v;}
	void pushdown(int now){if(!t[now].tag) return ;puttag(lson,t[now].tag);puttag(rson,t[now].tag);t[now].tag=0;}
	void modify(int now,int l,int r,int v){
		if(l<=t[now].l&&t[now].r<=r){if(t[now].mx<=v) return ;if(t[now]._mx<v){puttag(now,v);return ;}}
		pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(l<=mid) modify(lson,l,r,v);if(mid<r) modify(rson,l,r,v);pushup(now);
	}
}B;
signed main(){
	n=read();m=read();cin>>s;s=" "+s;A.build(1,1,n);B.build(1,1,n);
	for(int i=1,L=1;i<=n;i++){if(s[i]=='0') L=i+1;B.modify(1,i,i,L);}cout<<B.t[1].sum<<'\n';
	while(m--){
		int l=read(),r=read(),v=read();A.modify(1,l,r,v);
		if(v){int L=r-A.Qr(1,1,r)+1,R=l+A.Ql(1,l,n)-1;B.modify(1,L,R,L);}cout<<B.t[1].sum<<'\n';
	}
	return 0;
}
```
