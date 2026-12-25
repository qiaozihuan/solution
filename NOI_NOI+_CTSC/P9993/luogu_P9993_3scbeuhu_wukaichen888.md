时限 40s？可惜我人傻常数大，$O(n^2)$ 暴力只有 6pts。

于是大概就考虑分块写个 $O(n\sqrt n\log n)$ 的东西。

先按块长 $K=\sqrt n$ 分块。

小块修改查询直接暴力即可。

大块修改维护 $tag$，$tag1$，分别表示这个块整体加上多少，$tag$ 下放之前 $tag$ 的最大值。

大块查询则是将 $a$ 排序，历史最值做前缀和，查询时 lower_bound 到合法前缀计算该前缀历史最值即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=1e6+5,inf=1e18+1;
int n,m,K,pos[N],L[1005],R[1005];
int op[N],X[N],Y[N],Z[N],l,r;
ll ans[N],a[N],b[N],tag,tag1;
char *p1,*p2,buf[10000005];
#define nc() getchar() 
int read(){
	int x=0,f=1;char ch=nc();
	while(ch<48||ch>57){if(ch=='-')f=-1;ch=nc();}
	while(ch>=48&&ch<=57){x=x*10+ch-48,ch=nc();}
	return x*f;
}
ll qwq[N],pre[N];
struct node{ll val,his;}c[N];
bool cmp(node x,node y){return x.val<y.val;}
void pushdown(){
	for(int i=l;i<=r;i++) b[i]=max(b[i],a[i]+tag1),a[i]+=tag;
	tag=tag1=0;
	for(int i=l;i<=r;i++) c[i]=node{a[i],b[i]};
	sort(c+l,c+r+1,cmp);
	pre[l-1]=-inf;
	for(int i=l;i<=r;i++) pre[i]=max(pre[i-1],c[i].his);
	for(int i=l;i<=r;i++) qwq[i]=c[i].val;
}
int main(){
//	freopen("data.in","r",stdin);
//	freopen("data.out","w",stdout);
	n=read(),m=read(),K=sqrt(n);
	for(int i=1;i<=n;i++) b[i]=a[i]=read();
	for(int i=1;i<=n;i++) pos[i]=(i-1)/K+1;
	for(int i=1;i<=n;i++) R[pos[i]]=i;
	for(int i=n;i;i--) L[pos[i]]=i;
	for(int i=1;i<=m;i++)
		op[i]=read(),X[i]=read(),Y[i]=read(),Z[i]=read(),ans[i]=-inf;
	for(int i=1;i<=pos[n];i++){
		l=L[i],r=R[i];
		tag=tag1=0;
		pushdown();
		for(int j=1;j<=m;j++){
			if(r<X[j]) continue;
			if(Y[j]<l) continue;
			if(X[j]<=l&&r<=Y[j]){
				if(op[j]==1) tag+=Z[j],tag1=max(tag,tag1);
				else{
					int p=lower_bound(qwq+l,qwq+r+1,Z[j]-tag)-qwq-1;
					if(p==l-1) continue;
					ans[j]=max(ans[j],pre[p]);
					ans[j]=max(ans[j],qwq[p]+tag1);
				}
			}
			else{
				if(op[j]==1){
					pushdown();
					for(int p=max(X[j],l);p<=min(Y[j],r);p++) a[p]+=Z[j];
					pushdown();
				}
				else{
					for(int p=max(X[j],l);p<=min(Y[j],r);p++)
						if(a[p]+tag<Z[j])
							ans[j]=max(ans[j],max(a[p]+tag1,b[p]));
				}
			}
		}
	}
	for(int i=1;i<=m;i++)
		if(op[i]==2)
			if(ans[i]==-inf) puts("-inf");
			else printf("%lld\n",ans[i]);
	return 0;
}
```
