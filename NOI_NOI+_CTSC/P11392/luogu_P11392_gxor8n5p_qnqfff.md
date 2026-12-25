### 思路

容易发现对于一组 $(a,b,c)$，若存在 $a<d<b$ 且 $\min(A_a,A_b)\leq A_d$ 则把小的那个换成 $d$ 一定不劣，所以只需要考虑不存在 $d$ 的 $(a,b)$，这样的 $(a,b)$ 只有 $O(N)$ 组，直接单调栈求出来就行了。

把询问离线挂左端点，那么对于一组 $(a,b)$ 可以贡献到的区间是 $[2b-a,n]$，线段树维护对于一个 $c$ 最大的 $A_a+A_b$，和区间最大的 $A$ 即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){char c=getchar();int p=0,flg=1;while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,a[500010],R[500010],st[500010],top,ans[500010],qr[500010];vector<int>M[500010],Q[500010];struct seg{int l,r,A,mx,tag;}t[2000010];
#define lson now<<1
#define rson now<<1|1
void build(int now,int l,int r){
	t[now]={l,r};if(l==r){t[now].mx=t[now].A=a[l];return ;}
	int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);t[now].mx=max(t[lson].mx,t[rson].mx);t[now].A=max(t[lson].A,t[rson].A); 
} 
void puttag(int now,int v){t[now].mx=max(t[now].mx,v+t[now].A);t[now].tag=max(t[now].tag,v);}
void pushdown(int now){if(!t[now].tag) return ;puttag(lson,t[now].tag);puttag(rson,t[now].tag);t[now].tag=0;}
void modify(int now,int l,int r,int v){
	if(l<=t[now].l&&t[now].r<=r){puttag(now,v);return ;}
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(l<=mid) modify(lson,l,r,v);if(mid<r) modify(rson,l,r,v);t[now].mx=max(t[lson].mx,t[rson].mx); 
}
int query(int now,int l,int r){
	if(l<=t[now].l&&t[now].r<=r) return t[now].mx;
	pushdown(now);int mid=(t[now].l+t[now].r)>>1,res=0;if(l<=mid) res=max(res,query(lson,l,r));if(mid<r) res=max(res,query(rson,l,r));return res;
}
signed main(){
	n=read();for(int i=1;i<=n;i++) a[i]=read();
	for(int i=1;i<=n;i++){
		while(top&&a[st[top]]<a[i]) M[st[top]].push_back(i),top--;
		if(top) M[st[top]].push_back(i);st[++top]=i;	
	}m=read();for(int i=1;i<=m;i++){int l=read();qr[i]=read();Q[l].push_back(i);}
	build(1,1,n);for(int i=n;i;i--){
		for(auto j:M[i]) if((j<<1)-i<=n) modify(1,(j<<1)-i,n,a[i]+a[j]);
		for(auto j:Q[i]) ans[j]=max(ans[j],query(1,i,qr[j]));
	}for(int i=1;i<=m;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
