看到前 $k$ 大，第一想法就是判掉 $k=0$，然后枚举第 $k$ 大。

于是我们从小到大扫描 $a$ 数组（对于相等的数随便钦定大小），维护 $>a_i$ 的数的集合。

设 $i$ 前面第 $x$ 个 $>a_i$ 的数为 $L_x$，$i$ 后面的第 $y$ 个 $>a_i$ 的数为 $R_y$。考虑枚举 $x$，显然 $y=k-1-x$，那么左右端点需要满足 $L_{x-1}<l \le L_x,R_x\le r< R_{x+1}$。要求 $s_r-s_{l-1}$ 的最大值，直接查 $[R_x,R_{x+1}-1]$ 的最大值减 $[L_{x-1},L_x-1]$ 的最小值即可，ST 表维护。最后中间还要减去那些 $\ge a_i$ 的数。

对于这个集合，我们要支持动态删点，查前驱后继，链表可以实现。（如果是从大到小加入，还需要加上 set，非常麻烦，但题解区好像都是这么写的，不太理解）。

时间复杂度 $O(nk+n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=2e5+5;
ll n,k,a[N],id[N],l[N],r[N],b[N],s[N],pre[N],lg[N],mx[20][N],mi[20][N],ans=-1e18;
bool cmp(ll x,ll y){return a[x]<a[y];}
ll qmi(ll L,ll R){
	if(L>R) return 1e18; 
	ll len=lg[R-L+1];
	return min(mi[len][L],mi[len][R-(1<<len)+1]);
}
ll qmx(ll L,ll R){
	if(L>R) return -1e18;
	ll len=lg[R-L+1];
	return max(mx[len][L],mx[len][R-(1<<len)+1]);
}
int main(){
    ios::sync_with_stdio(0);
    cin>>n>>k;
    for(ll i=1;i<=n;i++){
    	cin>>a[i],id[i]=i,s[i]=s[i-1]+a[i];
    	if(i!=1) lg[i]=lg[i/2]+1;
    	mi[0][i]=mx[0][i]=s[i];
	}
	for(ll j=1;j<20;j++){
		for(ll i=0;i+(1<<j)-1<=n;i++){
			mi[j][i]=min(mi[j-1][i],mi[j-1][i+(1<<j-1)]);
			mx[j][i]=max(mx[j-1][i],mx[j-1][i+(1<<j-1)]);
		}
	} 
    if(k==0){
        ll f=0;
        for(ll i=1;i<=n;i++) f=max(0ll,f)+a[i],ans=max(ans,f);
        cout<<ans;return 0;
    }
    sort(id+1,id+n+1,cmp);r[0]=1;l[n+1]=n;
    for(ll i=1;i<=n;i++) l[i]=i-1,r[i]=i+1;
    for(ll i=1;i<=n;i++){
        ll x=id[i];
        for(ll j=0;j<=k;j++){
            b[j]=x;x=l[x];pre[j+1]=pre[j]+a[x];
        }x=id[i];
        ll suf=0;
        for(ll j=0;j<=k-1&&x!=n+1;j++){
            suf+=a[x];
            if(b[k-1-j]) ans=max(ans,qmx(x,r[x]-1)-qmi(b[k-j],b[k-1-j]-1)-suf-pre[k-1-j]);
            x=r[x];
        }
        l[r[id[i]]]=l[id[i]];r[l[id[i]]]=r[id[i]];
    }
    cout<<ans;
    return 0;
}
```
