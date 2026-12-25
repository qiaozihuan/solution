我都能秒。。。

考虑把所有点向某个方向的行为看成这个场馆往反方向平移。每次操作后答案加上当前剩余的点数。显然没次剩余的点数都应该是一个 $k$ 维立方体。具体的对于第 $t$ 次而言，其中第 $i$ 维长度为 $w_i+\min_{j\leq t} P_{j,i}-\max_{j\leq t} P_{j,i}$，其中 $P_j$ 表示经过 $j$ 次操作后场馆偏移的 $k$ 维向量。如果一次偏移之后某一位长度变为 $0$ 就退出。

至此我们有了一个 $\mathcal O(nkw)$ 的算法，可以获得 $30$ 分左右。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define MP make_pair
mt19937 rnd(time(0));
const int MAXN=5e5+5;
const int MOD=1e9+7;
int n,k;
ll le[15],ri[15],now[15],w[15];
ll c[MAXN],d[MAXN];
ll calc(){
	ll ans=1;
	for(int i=1;i<=k;i++) ans=ans*(w[i]-le[i]-ri[i])%MOD;
	return ans;
}
bool allend(){
	for(int i=1;i<=k;i++) if(le[i]+ri[i]>=w[i]) return true;
	return false;
}
int main(){
	ios::sync_with_stdio(false);
	cin>>n>>k;
	for(int i=1;i<=k;i++) cin>>w[i];
	for(int i=1;i<=n;i++)
		cin>>c[i]>>d[i];
	ll sum=calc(),t=0;
	while(1){
		for(int i=1;i<=n;i++){
			now[c[i]]+=d[i];
			le[c[i]]=max(le[c[i]],-now[c[i]]);
			ri[c[i]]=max(ri[c[i]],now[c[i]]);
			if(allend()){cout<<sum%MOD<<endl;return 0;}
			else sum+=calc(); 
		}
		sum%=MOD;
	}
	
}
```

考虑优化。我们发现我们在循环所给的操作很浪费时间，不妨设一次操作后的偏移量所有位都 $\geq 0$（否则给这位所有元素取反）。那么 $\min P_{?,i}$ 在 $n$ 次后是不会变的了，这是因为每次偏移量都加上了 $P_{n,i}\geq 0$，肯定不会更小。

其次，$\max P_{?,i}$ 每 $n$ 次会增大 $P_{n,i}$，即 $\max P_{?,i}=P_{n,i}+\max P_{?-n,i}$。那么你会发现每个 $P_{xn+j,i}$ 都可以写成关于 $x$ 的一次函数。我们要求的是 $n$ 次 $k$ 个 $1$ 次函数的乘积，答案肯定是一个关于 $x$ 的不超过 $k$ 次的多项式。前缀和就是 $k+1$ 次的多项式。

那么做法是很显然的，暴力找出前 $k$ 轮，然后拉格朗日插值得到前 $n$ 的倍数次的和，最后处理余数部分即可。

时间复杂度：$\mathcal O(nk^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define MP make_pair
mt19937 rnd(time(0));
const int MAXN=5e5+5;
const int MOD=1e9+7;
int n,k;
ll le[15],ri[15],now[15],w[15];
ll _le[15],_ri[15],_now[15];
ll c[MAXN],d[MAXN];
ll val[15];
ll ksm(ll a,int b){ll res=1;while(b){if(b&1)res=res*a%MOD;a=a*a%MOD,b>>=1;}return res;} 
ll calc(){
	ll ans=1;
	for(int i=1;i<=k;i++) ans=ans*(w[i]-le[i]-ri[i])%MOD;
	return ans;
}
bool allend(){
	for(int i=1;i<=k;i++) if(le[i]+ri[i]>=w[i]) return true;
	return false;
}
bool notend(){
	for(int i=1;i<=k;i++) if(now[i]!=0) return false;
	return true;
}
ll laug(int n,ll x){
	ll sum=0;
	for(int i=0;i<=n;i++){
		ll res=val[i];
		for(int j=0;j<=n;j++) if(i!=j)
			res=res*(x-j+MOD)%MOD*ksm(i-j+MOD,MOD-2)%MOD;
		sum+=res;
	}
	return sum%MOD;
}
int main(){
	ios::sync_with_stdio(false);
	cin>>n>>k;
	for(int i=1;i<=k;i++) cin>>w[i];
	for(int i=1;i<=n;i++)
		cin>>c[i]>>d[i];
	ll sum=calc();
	for(int i=1;i<=n;i++){
		now[c[i]]+=d[i];
		le[c[i]]=max(le[c[i]],-now[c[i]]);
		ri[c[i]]=max(ri[c[i]],now[c[i]]);
		if(allend()){cout<<sum%MOD<<endl;return 0;}
		else sum+=calc(); 
	}
	if(notend()){cout<<"-1";return 0;}
	for(int i=1;i<=k;i++) if(now[i]<0){
		now[i]*=-1;
		for(int j=1;j<=n;j++) if(c[j]==i) d[j]*=-1;
		swap(le[i],ri[i]);
	}
	for(int i=1;i<=k;i++) _le[i]=le[i],_ri[i]=ri[i],_now[i]=now[i];
	val[0]=sum%MOD;
	ll sp=1e18;
	for(int i=1;i<=k;i++) if(now[i]>0) sp=min(sp,(w[i]-le[i]-ri[i])/now[i]);
	for(int i=1;i<=k+1;i++){
		for(int j=1;j<=n;j++){
			now[c[j]]+=d[j];
			le[c[j]]=max(le[c[j]],-now[c[j]]);
			ri[c[j]]=max(ri[c[j]],now[c[j]]);
			if(allend()){cout<<sum%MOD<<endl;return 0;}
			else sum+=calc(); 
		}
		sum%=MOD;
		val[i]=sum%MOD;
	}
	sum=laug(k+1,sp);
	for(int i=1;i<=k;i++){
		le[i]=_le[i];
		ri[i]=_ri[i]+sp*_now[i];
		now[i]=_now[i]*(sp+1);
	}
	for(int i=1;i<=n;i++){
		now[c[i]]+=d[i];
		le[c[i]]=max(le[c[i]],-now[c[i]]);
		ri[c[i]]=max(ri[c[i]],now[c[i]]);
		if(allend()){cout<<sum%MOD<<endl;return 0;}
		else sum+=calc(); 
	}
}

```
