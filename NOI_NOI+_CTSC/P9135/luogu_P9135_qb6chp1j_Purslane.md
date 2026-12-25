# Solution

简单数学题。

首先，考虑对于所有素数，求出它在 $r$ 中出现的最大幂次。假设质数 $p$ 的最大幂次为 $w_p$。那么所有数的最小公倍数就是 $\prod p^{w_p}$。

然后考虑你删掉了 $r_i$ 和 $r_j$ 并且加上了 $r_i+r_j$ 会产生什么样的影响。

我们发现，我们只需要关系质数的幂次中最大值，次大值和第三大值，我们记为 $a$，$b$ 和 $c$。

我们首先要明白一个事实：记 $v_p(n)$ 为 $n$ 中因子 $p$ 的个数。那么如果 $v_p(x) \neq v_p(y)$，那么 $v_p(x+y) = \min \{ v_p(x),v_p(y)\}$。

那么你考虑，如果 $a = b$，那么无论如何，$p$ 的最大幂次不会变小。我们直接忽略这个素数，最后只需要比较 $v_p(r_i+r_j)$ 和 $a$ 的大小即可。

否则，考虑如果你不取走最大值，那么实际上与上面这种情况是类似的。

因此我们只需要单独考虑取走了最大值的情况。

如果另一个取走了次大值，很显然 $v_p(r_i+r_j)=b$，最终 $p$ 的幂次是 $b$；如果另一个取走了其他的数，很显然 $v_p(r_i+r_j) \le b$，最终 $p$ 的幂次还是 $b$。

于是，相当于最大值自带一个 $p^{b-a}$ 的 debuff。

因此我们可以这样做：

每个数有一个权值 $c_i$ 表示它的 debuff。（这个对于每个质数可以单独处理出来）

考虑求出 $\sum_{i<j , r_i+r_j=t} c_ic_j$ 的值。这个可以 NTT 之后稍加处理即可。（删掉 $i=j$ 的部分之后除以 $2$，让我想起了 CMO2023P2 的惨状，痛失 $21$ 分）

然后考虑处理一下 $t$ 中超过原有质因子最大幂次的质因子幂次。把所有答案一并修改一下即可。

好久没写代码了，可能写的有点丑，凑合着看看。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3e6+10,MOD=998244353;
int qpow(int base,int p) {
	int res=1;
	while(p) {
		if(p&1) res=res*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return res;
}
int n,m,a[MAXN],c[MAXN],fv[MAXN];
//=====POLY======
int rev[MAXN];
void init_rev(int l,int r,int val) {
	int mid=l+r>>1;
	rev[mid+1]+=val,rev[r+1]-=val;
	if(l==r) return ;
	init_rev(l,mid,val<<1),init_rev(mid+1,r,val<<1);
	return ;	
}
void NTT(int *f,int op) {
	ffor(i,0,m-1) if(rev[i]>i) swap(f[i],f[rev[i]]);
	int lst=1;
	while(lst<m) {
		int len=lst,omega=qpow(3,(MOD-1)/(lst<<1)); lst<<=1;
		if(op==-1) omega=qpow(omega,MOD-2);
		ffor(i,0,m/lst-1) {
			int l=i*lst,r=(i+1)*lst-1,tmp=1;
			ffor(j,l,l+len-1) {
				int x=f[j],y=f[j+len];
				f[j]=(x+tmp*y)%MOD,f[j+len]=(x-tmp*y)%MOD,tmp=tmp*omega%MOD;
			}
		}
	}
	if(op==-1) {
		int inv=qpow(m,MOD-2);
		ffor(i,0,m-1) f[i]=f[i]*inv%MOD;	
	}
	return ;
}
//======Number Theory=====
int flg[MAXN],lst[MAXN];
vector<int> pr;
void init(int Mx) {
	ffor(i,2,Mx) {
		if(flg[i]==0) pr.push_back(i),lst[i]=i;
		for(auto v:pr) {
			if(i*v>Mx) break;
			flg[i*v]=1,lst[i*v]=v;
			if(i%v==0) break;
		}
	}
	return ;
}
//=====Two values=====
pair<int,int> mx[MAXN],nmx[MAXN];
void update(int pos,pair<int,int> pr) {
	if(pr>mx[pos]) nmx[pos]=mx[pos],mx[pos]=pr;
	else if(pr>nmx[pos]) nmx[pos]=pr;
	return ;
}
void dvd(int v,int id) {
	while(v!=1) {
		int p=lst[v],cnt=0;
		while(v%p==0) cnt++,v/=p;
		update(p,{cnt,id});
	}
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n; ffor(i,1,n) cin>>a[i];
	m=(1<<21); init_rev(0,m-1,1); ffor(i,1,m-1) rev[i]+=rev[i-1];
	init(2000000);
	ffor(i,1,n) dvd(a[i],i),c[i]=1;
	for(auto p:pr) {
		if(mx[p].first==nmx[p].first) continue ;
		c[mx[p].second]=c[mx[p].second]*qpow(qpow(p,MOD-2),mx[p].first-nmx[p].first)%MOD;
	}
	ffor(i,1,n) fv[a[i]]=(fv[a[i]]+c[i])%MOD;
	NTT(fv,1);
	ffor(i,0,m-1) fv[i]=fv[i]*fv[i]%MOD;
	NTT(fv,-1);
	int ans=0,tmp=1;
	ffor(i,1,n) fv[a[i]+a[i]]=(fv[a[i]+a[i]]-c[i]*c[i])%MOD;
	ffor(i,0,m-1) fv[i]=(fv[i]*(MOD+1)/2)%MOD;
	for(auto p:pr) tmp=tmp*qpow(p,mx[p].first)%MOD;
	ffor(i,1,2000000) {
		int mul=1,k=i;
		while(k!=1) {
			int p=lst[k],cnt=0;
			while(k%p==0) cnt++,k/=p;
			if(cnt>mx[p].first) mul=mul*qpow(p,cnt-mx[p].first);	
		}
		ans=(ans+tmp*mul%MOD*fv[i])%MOD;
	}
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
```
