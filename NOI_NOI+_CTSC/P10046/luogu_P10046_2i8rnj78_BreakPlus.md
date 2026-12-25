把绝对值拆开，$|a_i - b_j| = \max(a_i-b_j, b_j-a_i)$。每个 $a_i$ 或 $b_i$ 的贡献均为 $1$ 或 $-1$，且 $1$ 和 $-1$ 的数量相等，均为 $n$。

我们令 $P$ 表示 $a_i,b_i$ 均为正贡献的 $i$ 的数量；$Q_1$ 表示 $a_i$ 为正，$b_i$ 为负的数量；$Q_2$ 表示 $a_i$ 为负，$b_i$ 为正的数量。考虑怎样的三元组 $(P, Q_1, Q_2)$ 合法。

首先有 $2P + Q_1 + Q_2 = n$。这是因为 $a_i,b_i$ 均为正和均为负的数量肯定相等（正负总数量相等）。

转化一下题目要求，其实就是问能不能构造出一个把所有 $i$ 串起来的环，且对于环上一条边 $i_1 \to i_2$，$b_{i_1}$ 和 $a_{i_2}$ 的贡献一正一负。

发现若 $P>0$，可以从一个“正正”开始，依次连接所有的“正负”，再连接到一个“负负”，然后一次连接所有的“负正”，最后“负负”“正正”交替串联。

若 $P=0$，显然当 $Q_1Q_2 > 0$ 是不行的，$Q_1Q_2 = 0$ 则可以。

先贪心取 $n$ 个较大值为正贡献，然后枚举一个“正正”进行调整。注意分讨 $P$。就做完了。

```cpp
ll n;
struct Node{
	ll val, id, tp;
}node[200005];
ll f[2][100005], a[2][100005];
ll calc(){
	ll ans = 0;
	for(ll i=1;i<=n;i++){
		ans += (f[0][i]*2-1) * a[0][i];
		ans += (f[1][i]*2-1) * a[1][i];
	}
	return ans;
}

ll qz[2][100005], hz[2][100005];
void solve(){
	n=read();
	for(ll i=1;i<=n;i++) {
		a[0][i]=read(); node[2*i-1].val=a[0][i];
		node[2*i-1].id=i;
		a[1][i]=read(); node[2*i].val=a[1][i];
		node[2*i].id=i; node[2*i].tp=1;
	}
	ll ans = 0;
	for(ll i=1;i<=n;i++) f[0][i] = 1; ans = max(ans, calc());
	memset(f, 0, sizeof(f));
	for(ll i=1;i<=n;i++) f[1][i] = 1; ans = max(ans, calc());
	memset(f, 0, sizeof(f));

	sort(node+1, node+2*n+1, [](Node A, Node B){ return A.val > B.val; });
	for(ll i=1;i<=n;i++){
		f[node[i].tp][node[i].id] = 1;
	}
	ll cnt = 0, cnt2 = 0;
	for(ll i=1;i<=n;i++){
		if(f[0][i] == f[1][i]) ++cnt;
		else{
			if(f[0][i]) ++cnt2;
		}
	}
	if(cnt || cnt2 == 0 || cnt2 == n){
		printf("%lld\n", calc());
		return;
	}
	ll now = calc();
	memset(qz[1], 63, sizeof(qz[1]));
	memset(hz[1], 63, sizeof(hz[1]));
	for(ll i=1;i<=n;i++){
		if(f[0][i] == 0) qz[0][i] = max(a[0][i], qz[0][i-1]);
		if(f[0][i] == 1) qz[1][i] = min(a[0][i], qz[1][i-1]);
		if(f[1][i] == 0) qz[0][i] = max(a[1][i], qz[0][i-1]);
		if(f[1][i] == 1) qz[1][i] = min(a[1][i], qz[1][i-1]);
	}
	for(ll i=n;i>=1;i--){
		if(f[0][i] == 0) hz[0][i] = max(a[0][i], hz[0][i+1]);
		if(f[0][i] == 1) hz[1][i] = min(a[0][i], hz[1][i+1]);
		if(f[1][i] == 0) hz[0][i] = max(a[1][i], hz[0][i+1]);
		if(f[1][i] == 1) hz[1][i] = min(a[1][i], hz[1][i+1]);
	}
	for(ll i=1;i<=n;i++){
		if(f[0][i] == 0){
			ll A = now + 2 * (a[0][i] - min(qz[1][i-1], hz[1][i+1]));
			ll B = now + 2 * (max(qz[0][i-1], hz[0][i+1]) - a[1][i]);
			ans = max({ans, A, B});
		}else{
			ll A = now + 2 * (a[1][i] - min(qz[1][i-1], hz[1][i+1]));
			ll B = now + 2 * (max(qz[0][i-1], hz[0][i+1]) - a[0][i]);
			ans = max({ans, A, B});
		}
	}
	printf("%lld\n", ans);
}
```
