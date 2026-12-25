JOI 真题抢先吃。

假设原序列为 $A$，注意到冒泡排序的性质：

- 在进行 $c$ 次 $1$ 操作后，假设现在的序列为 $A'$，则 $A'$ 的前 $x$ 个数一定出现在 $A$ 的前 $x+c$ 个数，且是这 $x+c$ 个数中的前 $x$ 小。

主要是根据冒泡排序交换的性质，最终一个位置上的数一定在原数列一个区间范围内。

我们记录 $c$ 的大小，然后在查询的时候把询问拆分成两个前缀，那么只需要主席树静态维护一个前缀前 $x$ 小的和即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define yes cout<<'Y'<<'E'<<'S'<<endl
#define no cout<<'N'<<'O'<<endl
#define im cout<<-1<<endl
#define debug(x) cerr<<#x<<':'<<x<<endl
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
#define couts(x) cout<<setprecision(x)<<fixed
void Ios(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
}
const int N=1e6+5;
int n,m,c,a[N],rt[N],b[N],tip;
struct dot{
    int lc,rc,v,sum;
};
namespace sgm{
    dot d[N<<5];
    void build(int l,int r){
        int x=++tip;
        if (l==r) return;
        int mid=(l+r)>>1;
        d[x].lc=tip+1,build(l,mid);
        d[x].rc=tip+1,build(mid+1,r);
    }
    void upd(int x,int l,int r,int t){
        d[++tip]=d[x],x=tip;
        d[x].v++,d[x].sum+=b[t];
        if (l==r) return;
        int mid=(l+r)>>1,lt=tip;
        if (t<=mid){
            upd(d[x].lc,l,mid,t);
            d[x].lc=lt+1;
        }
        else{
            upd(d[x].rc,mid+1,r,t);
            d[x].rc=lt+1;
        }
    }
    int query(int x,int y,int l,int r,int k){
        if (l>=r)
            return k*b[l];
        int mid=(l+r)>>1,v=d[d[y].lc].v-d[d[x].lc].v;
        if (v>=k)
            return query(d[x].lc,d[y].lc,l,mid,k);
        else return d[d[y].lc].sum-d[d[x].lc].sum+query(d[x].rc,d[y].rc,mid+1,r,k-v);
    }
};
using namespace sgm;
void solve(){
	cin>>n;
	fo(i,1,n)
		cin>>a[i],b[i]=a[i];
    sort(b+1,b+n+1);
	int siz=unique(b+1,b+n+1)-b-1;
	rt[0]=1,build(1,siz);
	fo(i,1,n){
		int id=lower_bound(b+1,b+siz+1,a[i])-b;
		rt[i]=tip+1,upd(rt[i-1],1,siz,id);
	}
	cin>>m;
    while (m--){
		int op;
		cin>>op;
		if (op==1)
			c++;
		else{
			int l,r,rs=0;
			cin>>l>>r;
            rs+=query(rt[0],rt[min(n,r+c)],1,siz,r);
            rs-=query(rt[0],rt[min(n,l+c-1)],1,siz,l-1);
            cout<<rs<<'\n';
		}
    }
}
signed main(){
	Ios();
	int T=1;
	//cin>>T;
	while (T--)
		solve();
	return 0;
}
```
