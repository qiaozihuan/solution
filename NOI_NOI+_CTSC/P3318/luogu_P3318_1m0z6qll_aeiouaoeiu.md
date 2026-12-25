考虑循环移位的本质，将 $S$ 拆分为 $S_1+S_2$，加号表示字符串连接，那么 $S_2+S_1$ 就是 $S$ 的一个循环移位。

用相同方法处理本题。可以发现一个双循环字符串一定可以表示成 $S=A+B+B+A$，其中 $A,B$ 为任意字符串。

不妨设 $n\ge m$，若 $n<m$ 则将 $S,T$ 交换并将其中字符串反转。则 $S_i$ 包括了拼接后字符串的整个 $A,B$ 信息。$S_i$ 可能的 $(A,B)$ 数量是 $\mathcal{O}(|S_i|)$ 的，不难直接枚举。得到 $(A,B)$ 后，期望的 $T$ 可以简单计算得出。用 hash 即可快速匹配。注意单个 $S_i$ 产生的期望的 $T$ 需要去重。

按理来说直接用 `std::map` 匹配是不可接受的大常数 $\mathcal{O}(V\log V)$，其中 $V$ 与字符总数同阶。`std::unordered_map` 由于其常数，也不太可行。然而本题数据显然比较难卡满，所以能够通过。不过实际上可以将需要匹配的 hash 值记录下来后 sort 一遍，然后双指针匹配，这样就是理论上也可以接受的小常数 $\mathcal{O}(V\log V)$ 了。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define pb emplace_back
using namespace std;
typedef long long ll;
typedef double db;
const ll maxn=4000007,ee=1e18;
const ll P1=993244853,P2=998244853,B1=127,B2=1919,B=1e9;
ll ts,tt,n,m,t1[maxn],t2[maxn],rt;
ll pw1[maxn],pw2[maxn],hs1[maxn],hs2[maxn];
vector<string> S,T;
void init(void){
	pw1[0]=pw2[0]=1;
	for(ll i=1;i<=max(n,m);i++){
		pw1[i]=pw1[i-1]*B1%P1;
		pw2[i]=pw2[i-1]*B2%P2;
	}
}
ll hsh(ll l,ll r){
	if(l>r) return 0;
	ll s1=(hs1[r]-pw1[r-l+1]*(l?hs1[l-1]:0)%P1+P1)%P1;
	ll s2=(hs2[r]-pw2[r-l+1]*(l?hs2[l-1]:0)%P2+P2)%P2;
	return s1*B+s2;
}
ll gts(ll l1,ll r1,ll l2,ll r2){
	ll k11,k12,k21,k22;
	if(l1>r1) k11=k12=0;
	else{
		k11=(hs1[r1]-pw1[r1-l1+1]*(l1?hs1[l1-1]:0)%P1+P1)%P1;
		k12=(hs2[r1]-pw2[r1-l1+1]*(l1?hs2[l1-1]:0)%P2+P2)%P2;
	}
	if(l2>r2) k21=k22=0;
	else{
		k21=(hs1[r2]-pw1[r2-l2+1]*(l2?hs1[l2-1]:0)%P1+P1)%P1;
		k22=(hs2[r2]-pw2[r2-l2+1]*(l2?hs2[l2-1]:0)%P2+P2)%P2;
	}
	k11=(k11*pw1[r2-l2+1]+k21)%P1;
	k12=(k12*pw2[r2-l2+1]+k22)%P2;
	return k11*B+k12;
}
int main(void){
    //freopen("data.in","r",stdin);
    //freopen("data.out","w",stdout);
    ios::sync_with_stdio(0);
    cin>>ts>>tt>>n>>m;
    init();
    S.resize(ts),T.resize(tt);
    for(ll i=0;i<ts;i++) cin>>S[i];
    for(ll i=0;i<tt;i++) cin>>T[i];
    if(n<m){
    	swap(ts,tt),swap(n,m);
    	swap(S,T);
    	for(ll i=0;i<ts;i++) reverse(S[i].begin(),S[i].end());
    	for(ll i=0;i<tt;i++) reverse(T[i].begin(),T[i].end());
    }
	for(ll i=0,v1,v2;i<tt;i++){
		v1=v2=0;
		for(ll j=0;j<m;j++){
			v1=(v1*B1+T[i][j])%P1;
			v2=(v2*B2+T[i][j])%P2;
		}
		t1[i]=v1*B+v2;
	}
	sort(t1,t1+tt);
	ll mid=(n+m)>>1,ro;
	for(ll i=0,l,r,len;i<ts;i++){
		hs1[0]=hs2[0]=S[i][0],ro=rt;
		for(ll j=1;j<n;j++){
			hs1[j]=(hs1[j-1]*B1+S[i][j])%P1;
			hs2[j]=(hs2[j-1]*B2+S[i][j])%P2;
		}
		for(ll j=1;j<=mid;j++){
			len=min(j,n-mid),l=mid-j,r=mid+j-1;
			if(hsh(l,l+len-1)!=hsh(mid,mid+len-1)) continue;
			if(r<n){
				if(hsh(0,n-r-2)!=hsh(r+1,n-1)) continue;
				t2[rt++]=hsh(n-r-1,l-1);
			}else{
				t2[rt++]=gts(n-r+mid-1,mid-1,0,mid-j-1);
			}
		}
		sort(t2+ro,t2+rt);
		rt=unique(t2+ro,t2+rt)-t2;
	}
	sort(t2,t2+rt);
	ll ans=0;
	for(ll i=0,l=0,c=0,lst=-1;i<tt;i++){
		if(lst<t1[i]){
			for(;l<rt&&t2[l]<t1[i];l++);
			if(l>=rt) break;
			lst=t2[l],c=l;
			for(;l<rt&&t2[l]==lst;l++);
		}
		if(lst==t1[i]) ans+=l-c;
	}
	cout<<ans<<"\n";
    return 0;
}
```
:::
