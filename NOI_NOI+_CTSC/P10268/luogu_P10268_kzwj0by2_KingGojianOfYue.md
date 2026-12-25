考虑莫队，用并查集维护连通性。

但显然并查集不太能支持删除，回滚一下变成只加点的。

注意到此时用启发式合并复杂度是 $O(n\sqrt n\log n)$ 的。由于路径压缩由于递归可能造成的逆天常数，我们改用不需要递归折半压缩加上启发式合并，这玩意也是可以分析到 $O(n\sqrt n\alpha(n))$ 的。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
//此处省略快读
#define mod 1000000007
constexpr int N=2e5+5;
int block=620;
int n,m,q,u[N],v[N],f[N],siz[N],f1[N],siz1[N],ans[N];long long s1[N],s[N],a[N];__int128 sum,now;
struct node{int l,r,id;}qu[N];
inline int find(int x){while(x!=f[x])x=f[x]=f[f[x]];return x;}
inline int fin1(int x){while(x!=f1[x])x=f1[x]=f1[f1[x]];return x;}
int main(){
	cin>>n>>m>>q;long long inv=0,fr1=1,fr2=1;block=m/sqrt(q);block=max(block,1);
	if(n!=1){while(fr1%n!=0)fr1+=mod;while(fr2%(n-1)!=0)fr2+=mod;inv=(fr1/n)*(fr2/(n-1))%mod*2%mod;}
	for(int i=1;i<=n;++i)cin>>a[i];
	for(int i=1;i<=m;++i)cin>>u[i]>>v[i];
	for(int i=1;i<=q;++i)cin>>qu[i].l>>qu[i].r,qu[i].id=i;
	sort(qu+1,qu+q+1,[](node&x,node&y){return(x.l/block!=y.l/block)?(x.l<y.l):(x.r<y.r);});
	for(int i=1,l=1e9,r=block-2;i<=q;++i){
		if(l/block!=qu[i].l/block){
			l=qu[i].l/block*block+block-1,r=l-1,sum=0,
			iota(f+1,f+n+1,1),__builtin_memcpy(s,a,sizeof(long long)*(n+2)),fill(siz+1,siz+n+1,1);
		}
		if(qu[i].l/block==qu[i].r/block){now=0;
			for(int j=qu[i].l;j<=qu[i].r;++j)f1[u[j]]=u[j],f1[v[j]]=v[j],
			siz1[u[j]]=siz1[v[j]]=1,s1[u[j]]=a[u[j]],s1[v[j]]=a[v[j]];
			for(int j=qu[i].l,x,y;j<=qu[i].r;++j){
				x=fin1(u[j]),y=fin1(v[j]);if(x!=y)now+=s1[x]*(__int128)s1[y],
				(siz1[x]<siz1[y])?(siz1[y]+=siz1[x],s1[y]+=s1[x],f1[x]=y)
				:(siz1[x]+=siz1[y],s1[x]+=s1[y],f1[y]=x);
			}
		}else{
			while(r<qu[i].r){
				++r;int x=find(f[u[r]]),y=find(f[v[r]]);if(x!=y)sum+=s[x]*(__int128)s[y],
				(siz[x]<siz[y])?(siz[y]+=siz[x],s[y]+=s[x],f[x]=y)
				:(siz[x]+=siz[y],s[x]+=s[y],f[y]=x);
			}now=sum;
			for(int j=qu[i].l,x,y;j<l;++j){x=find(u[j]),y=find(v[j]);
				f1[u[j]]=f1[x]=x,f1[v[j]]=f1[y]=y,s1[x]=s[x],
				s1[y]=s[y],s1[u[j]]=s[u[j]],s1[v[j]]=s[v[j]],
				siz1[x]=siz[x],siz1[y]=siz[y];
			}
			for(int j=qu[i].l,x,y;j<l;++j){
				x=fin1(u[j]),y=fin1(v[j]);if(x!=y)now+=s1[x]*(__int128)s1[y],
				(siz1[x]<siz1[y])?(siz1[y]+=siz1[x],s1[y]+=s1[x],f1[x]=y)
				:(siz1[x]+=siz1[y],s1[x]+=s1[y],f1[y]=x);
			}
		}ans[qu[i].id]=now%mod*inv%mod;
	}
	for(int i=1;i<=q;++i)cout<<ans[i]<<'\n';
	return 0;
}
```
