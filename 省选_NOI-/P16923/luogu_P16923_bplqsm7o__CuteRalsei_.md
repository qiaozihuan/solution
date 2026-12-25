花了 $2$ 小时才发现段数等于长度减去相邻颜色相同数量。没救了。

也就是 $r-l+1-\sum_{i=l+1}^r[c_i=c_{i-1}]$。

那么只需要考虑 $\mathbb E\left[\sum_{i=l+1}^r[c_i=c_{i-1}]\right]=\sum_{i=l+1}^r\mathbb P[c_i=c_{i-1}]$。

由于随机打乱所以 $\mathbb P[c_i=c_{i-1}]$ 应该相同。

那么维护 $\mathbb P[c_x=c_{x+1}]$ 即可。由于随机打乱所以其实 $\mathbb P[c_x=c_{x+1}]=\mathbb P[c_x=c_{y}]$，其中 $x\neq y$。这个就是[P1494 [国家集训队] 小 Z 的袜子](https://www.luogu.com.cn/problem/P1494)。根据结论，为 $\dfrac{\sum_{i=1}^nt_i^2-(r-l+1)}{(r-l+1)(r-l)}$。

所以期望为 $\dfrac{\sum_{i=1}^nt_i^2-(r-l+1)}{r-l+1}$。

答案为 $r-l+1-\dfrac{\sum_{i=1}^nt_i^2-(r-l+1)}{r-l+1}$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
const int maxn=1e5+10;
int a[maxn],t[maxn],ex,ans[maxn],T,L,R;
int qpow(int a,int b){
    if(b==1)return a;
    if(b==0)return 1;
    int h=qpow(a,b>>1);
    return h*h%mod*(b&1?a:1)%mod;
}
int inv(int x){return qpow(x,mod-2);}
int pos(int x){return (x-1)/T+1;}
struct qry{
	int l,r,id;
	friend bool operator<(qry aa,qry bb){
		if(pos(aa.l)==pos(bb.l))return aa.r<bb.r;
		return aa.l<bb.l;
	}
}b[maxn];
void add(int x){
    ex-=t[x]*t[x]%mod;
    if(ex<0)ex+=mod;
    t[x]++;
    ex+=t[x]*t[x]%mod;
}
void del(int x){
    ex-=t[x]*t[x]%mod;
    ex%=mod;
    if(ex<0)ex+=mod;
    t[x]--;
    ex+=t[x]*t[x]%mod;
    ex%=mod;
}
void move(int id){
	int l=b[id].l,r=b[id].r;
	while(L>l)L--,add(a[L]);
	while(R<r)R++,add(a[R]);
	while(L<l)del(a[L]),L++;
	while(R>r)del(a[R]),R--;
}
#define endl '\n'
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    // freopen("rune.in","r",stdin);
    // freopen("rune.out","w",stdout);
    int TT;
    cin>>TT;
    while(TT--){
        int n,q;
        cin>>n>>q;
        T=max(1.00,n/sqrt(q));
        L=1,R=0;
        for(int i=1;i<=n;i++)cin>>a[i],t[i]=0;
        ex=0;
        for(int i=1;i<=q;i++){//连续段=r-l+1-相邻同色的期望数
            cin>>b[i].l>>b[i].r;
            b[i].id=i;
        }
        sort(b+1,b+q+1);
        for(int i=1;i<=q;i++){
            move(i);
            auto [l,r,id]=b[i];
            ans[id]=(r-l+1+mod-(ex+mod-(r-l+1))*inv(r-l+1)%mod)%mod;
        }
        for(int i=1;i<=q;i++)cout<<ans[i]<<endl;
    }
    return 0;
}
```
