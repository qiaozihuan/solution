含有最大值的区间信息求和考虑最值分治，最值分治后只需要求出当前区间最值两侧的所有前缀 $\gcd$ 信息，我们知道经典结论：每次加入一个数，$\gcd$ 最多只会下降 $\log V$ 次。所以最值两侧的前缀 $\gcd$ 值不同的段数各最多只有 $\log V$ 段，求出后直接枚举算答案这部分的复杂度就是 $O(n\log^2V)$ 的，接下来考虑求出所有所有前缀 $\gcd$ 值不同的段：使用 ST 表或猫树维护区间 $\gcd$，因为值是单调的，所以可以二分求出每一段的末尾，计算时间复杂度是 $O(n\log n\log^2V)$ 的，但是你考虑这个东西的常数怎么看怎么小，所以是可以通过的。

::::info[时间复杂度 $O(n\log n\log^2V)$，点此查看代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=200005,mod=1000000007;
#define int long long
int n,tp,ans,a[N],ls[N],rs[N],st[N];
int gcd(int a,int b){return !b?a:gcd(b,a%b);}
struct Meow_tree{
	int num[N],lg[N<<2],tr[20][N];
	void build(int l,int r,int dep,int p){
		if(l>n)  return;
		if(l==r)  return num[l]=p,void();
		int mid=(l+r)>>1,up=min(mid,n);tr[dep][up]=a[up];
		for(int i=up-1;i>=l;i--)
			tr[dep][i]=gcd(tr[dep][i+1],a[i]);
		if(mid+1<=n){
			up=min(r,n),tr[dep][mid+1]=a[mid+1];
			for(int i=mid+2;i<=up;i++)
				tr[dep][i]=gcd(tr[dep][i-1],a[i]);
		}
		build(l,mid,dep+1,p<<1),build(mid+1,r,dep+1,p<<1|1);
	}
	void build(){
		int trlen=1;
		while(trlen<n)  trlen<<=1;
		for(int i=1;i<=(trlen<<1);i++)  lg[i]=lg[i>>1]+1;
		build(1,trlen,1,1);
	}
	int query(int l,int r){
		if(l==r)  return a[l];
		int dep=lg[num[l]]-lg[num[l]^num[r]];
		return gcd(tr[dep][l],tr[dep][r]);
	}
}MT;
void solve(int l,int r,int p){
    if(!p)  return void();
    solve(l,p-1,ls[p]),solve(p+1,r,rs[p]);
    vector<pair<int,int>> vl(0),vr(0);
    for(int now=p,ml=l,mr=p;now>=l;now=--mr,ml=l){
        int tmp=MT.query(now,p);
        while(ml<mr){
            int mid=(ml+mr)>>1;
            MT.query(mid,p)==tmp?mr=mid:ml=mid+1;
        }
        vl.emplace_back(now-ml+1,tmp);
    }
    for(int now=p,ml=p,mr=r;now<=r;now=++ml,mr=r){
        int tmp=MT.query(p,now);
        while(ml<mr){
            int mid=(ml+mr+1)>>1;
            MT.query(p,mid)==tmp?ml=mid:mr=mid-1;
        }
        vr.emplace_back(mr-now+1,tmp);
    }
    for(auto [le1,va1]:vl)  for(auto [le2,va2]:vr)
        ans=(ans+le1*le2%mod*gcd(va1,va2)%mod*a[p])%mod;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr),cout.tie(nullptr);
    cin>>n;
    for(int i=1;i<=n;i++)  cin>>a[i];
    MT.build();
    for(int i=1,k=tp=0;i<=n;st[++k]=i++,tp=k){
        while(k&&a[st[k]]<a[i])  k--;
        rs[st[k]]=bool(k)*i,ls[i]=(k<tp)*st[k+1];
    }
    solve(1,n,st[1]),cout<<ans<<"\n";
}
```
::::
