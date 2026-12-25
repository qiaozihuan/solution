卡着时限过的，可能不是正解。

先找出所有不美观的四元组，这个可以直接暴力 $O(n^2m^2)$ 求。

对于一对 $S,T$，操作后肯定不能增加不美观的组数，考虑哪些不美观的四元组消失了。

如果 $a,b$ 中有属于 $S$ 的或者 $b,c$ 中有属于 $T$ 的，我们就能把那一行 / 列中两个不相同的改成相同的，这一个不美观的四元组就消失了。

所以对每对 $S,T$，要求出满足 $a,b$ 属于 $S$ 或 $c,d$ 属于 $T$ 的个数。

把 $S,T$ 压到一个二进制数 $S'$ 里，就是求所有四元组 $(a,b,c,d)$ 中至少有一个属于 $S'$ 的个数。

考虑容斥，先把包含 $a,b,c,d$ 中任意一个的集合加上 $1$，然后把包含任意两个的减去 $1$，把包含任意 $3$ 个的加上 $1$，把全部包含的减去 $1$。

暴力就是直接高维前缀和做，时间复杂度 $O(2^{n+m}(n+m))$。

但是这个卡着时限过不去，考虑优化一下高维前缀和的过程。

一种做法是直接上 FWT，能变成 $O(2^{n+m-1}(n+m))$。

注意观察高维前缀和的代码。

```cpp
for(int i=1;i<=n+m;i++){
	for(int j=0;j<(1<<(n+m));j++){
		if((j>>(i-1))&1) sum[j]+=sum[j-(1<<(i-1))];
	}
}
```

发现第二层循环只用枚举包含 $2^{i-1}$ 的二进制数，考虑不枚举这一位，然后把枚举的 $j$ 分成两部分，然后中间拼上一个 $2^{i-1}$。

代码就变成这样。

```cpp
for(int i=1;i<=n+m;i++){
	for(int j=0;j<(1<<(n+m-1));j++){
		int now=j+(j>>(i-1)<<(i-1));
		int val=(1<<(i-1))+now;
		sum[val]+=sum[now];
	}
}
```

然后在枚举四元组的时候加一下卡常就能过。

具体代码如下。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define p_q priority_queue
#define pb push_back
#define mk make_pair
#define pii pair<ll,ll> 
#define ve vector
#define endl '\n'
#define fi first
#define se second
#define INF 0x3f3f3f3f
#define lowbit(x) (x&(-x))
namespace cute_fzj_kuai_ruarua{
	int n,m,a[15][15],k;
	struct node{
		int a,b,c,d;
	}b[100005];
	int tot=0;
	int sum[200000005];
	int cnt[30005];
	ull ksm(ull a,ll b){
		ull fac=1;
		while(b){
			if(b&1) fac=fac*a;
			a=a*a;
			b>>=1;
		}
		return fac;
	}
	void solve(){
		cin>>n>>m>>k;
		for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) cin>>a[i][j];
		if(k==1) cout<<((1<<n))*((1<<m))<<endl;
		if(k==1) return ;
		memset(cnt,0,sizeof cnt);
		for(int i=0;i<(1<<(n+m));i++) sum[i]=0;
		tot=0;
		for(int i=1;i<=n;i++){
			for(int j=i;j<=n;j++){
				for(int x=1;x<=m;x++){
					if(a[i][x]==a[j][x]) continue;
					for(int y=x;y<=m;y++){
						if(a[i][x]==a[j][y]&&a[i][y]==a[j][x]&&a[i][x]!=a[i][y]){
							tot++;
							int a_=(1<<(i-1));
							int b_=(1<<(j-1));
							int c_=(1<<(x+n-1));
							int d_=(1<<(y+n-1));
							sum[a_]++;
							sum[b_]++;
							sum[c_]++;
							sum[d_]++;
							sum[a_|b_]--;
							sum[a_|c_]--;
							sum[a_|d_]--;
							sum[b_|c_]--;
							sum[b_|d_]--;
							sum[c_|d_]--;
							sum[a_|b_|c_]++;
							sum[a_|b_|d_]++;
							sum[a_|c_|d_]++;
							sum[b_|c_|d_]++;
							sum[a_|b_|c_|d_]--;
						}
					}
				}
			}
		}
		for(int i=1;i<=n+m;i++){
			for(int j=0;j<(1<<(n+m-1));j++){
				int now=j+(j>>(i-1)<<(i-1));
				int val=(1<<(i-1))+now;
				sum[val]+=sum[now];
			}
		}
		for(int i=0;i<(1<<(n+m));i++){
			cnt[tot-sum[i]]++;
		}
		ull ans=0;
		for(int i=0;i<=30000;i++) ans=ans+ksm(cnt[i],k);
		cout<<ans<<endl;
	}
	void main(){
		int T;
		cin>>T;
		while(T--) solve();
	}
}
using namespace cute_fzj_kuai_ruarua;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cute_fzj_kuai_ruarua::main();
	return 0;
}
```
