考虑莫队，注意到 $xc(x)\le n$，使用 $O(1)$ 修改 $O(\sqrt n)$ 查询的值域分块即可做到 $O(n\sqrt n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define repll(i,l,r) for(ll i=(l);i<=(r);i++)
#define perll(i,r,l) for(ll i=(r);i>=(l);i--)
#define pb push_back
#define ins insert
#define clr clear
using namespace std;
namespace ax_by_c{
typedef long long ll;
const int N=2e5+5;
const int B=450;
int n,q,a[N];
int len,blk,bl[B],br[B],col[N];
struct Q{
	int l,r,id;
}qs[N];
int ans[N];
bool cmp(Q x,Q y){
	if(col[x.l]==col[y.l])return (col[x.l]&1)^(x.r<y.r);
	return x.l<y.l;
}
int cl,cr,cnt[N],cc[N];
int sc[N],bsc[B];
void _add(int x){
	if(!x)return ;
	sc[x]++;
	bsc[col[x]]++;
}
void _rem(int x){
	if(!x)return ;
	sc[x]--;
	bsc[col[x]]--;
}
void add_(int x){
	_rem(x*cc[x]);
	cc[x]++;
	_add(x*cc[x]);
}
void rem_(int x){
	_rem(x*cc[x]);
	cc[x]--;
	_add(x*cc[x]);
}
void add(int pos){
	rem_(cnt[a[pos]]);
	cnt[a[pos]]++;
	add_(cnt[a[pos]]);
}
void rem(int pos){
	rem_(cnt[a[pos]]);
	cnt[a[pos]]--;
	add_(cnt[a[pos]]);
}
int Q(){
	int p=0;
	rep(i,1,blk)if(bsc[i])p=i;
	if(!p)return 0;
	int res=0;
	rep(i,bl[p],br[p])if(sc[i])res=i;
	return res;
}
void slv(){
	scanf("%d %d",&n,&q);
	rep(i,1,n)scanf("%d",&a[i]);
	len=sqrt(n);
	while(br[blk]!=n){
		blk++;
		bl[blk]=br[blk-1]+1;
		br[blk]=min(bl[blk]+len-1,n);
		rep(i,bl[blk],br[blk])col[i]=blk;
	}
	rep(i,1,q)scanf("%d %d",&qs[i].l,&qs[i].r),qs[i].id=i;
	sort(qs+1,qs+1+q,cmp);
	cl=1,cr=0;
	rep(i,1,q){
		while(cr<qs[i].r)cr++,add(cr);
		while(qs[i].l<cl)cl--,add(cl);
		while(qs[i].r<cr)rem(cr),cr--;
		while(cl<qs[i].l)rem(cl),cl++;
		ans[qs[i].id]=Q();
	}
	rep(i,1,q)printf("%d\n",ans[i]);
}
void main(){
	int T=1;
	// int csid=0;scanf("%d",&csid);
    // scanf("%d",&T);
    while(T--)slv();
}
}
int main(){
	string __name="";
	if(__name!=""){
		freopen((__name+".in").c_str(),"r",stdin);
		freopen((__name+".out").c_str(),"w",stdout);
	}
	ax_by_c::main();
	return 0;
}
```
