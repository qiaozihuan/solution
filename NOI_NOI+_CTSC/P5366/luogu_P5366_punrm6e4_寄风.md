## 废话
妙妙题。

今天 CSP-S 联考，毒瘤出题人说为了防止 AK，在 T4 放了这题，然鹅对面学校还是有 3 人 AK 了，反倒是我们这边，没有一个人 AC。

因为我并不会 FWT，所以十分感谢[这篇题解](https://www.luogu.com.cn/blog/moonoshawott/solution-p5366)给我带来的启发。
## 正文

首先对于每组询问，可以直接特判掉 $x > n$ 或 $G \nmid X$ 或 $X \nmid L$ 的情况。

考虑想象一个 $cnt$ 函数，$cnt_{x,p}$ 代表在 $x$ 的质因数分解中 $p$ 的指数（也就是几次方）。然后套路质因数分解 $G$ 和 $L$，对于每个能整除 $L$ 的质数 $p$，这两个数的 $cnt$ 都比较好算，直接用 $\sqrt{L}$ 的时间预处理出来就行了，同时还可以预处理 $L$ 的质因数分解形式。

在质因数分解完后，问题就可以转化为以下形式：

请您在 $1$ 到 $n$ 之间选出若干个数 $k$，使其对于 $L$ 的任意一个质因子 $p$，满足 $\min \{ cnt_{k , p} \} = cnt_{G , p}$ 且 $\max \{ cnt_{k , p} \} = cnt_{L , p}$。

套路容斥，对于 $L$ 的每一个质因子 $p$，定义一个 $tot$ 变量，进行以下操作：

- $tot$ 加上 $\sum_{i = 1} ^ n (cnt_{i,p} \in [cnt_{G,p},cnt_{L,p}])$；
- $tot$ 减去 $\sum_{i = 1} ^ n (cnt_{i,p} \in [cnt_{G,p}+1,cnt_{L,p}])$；
- $tot$ 减去 $\sum_{i = 1} ^ n (cnt_{i,p} \in [cnt_{G,p},cnt_{L,p}-1])$；
- $tot$ 加上 $\sum_{i = 1} ^ n (cnt_{i,p} \in [cnt_{G,p}+1,cnt_{L,p}-1])$；

最后答案加上 $2 ^ {tot-1}$ 就行了。

补充：为什么要加上 $2 ^ {tot-1}$:

可以发现容斥后 $tot$ 代表的是能选几个数进来而不冲突，然后显然这些数构成了一个子集，在这里面，$x$ 是必须要选的，剩下的 $tot-1$ 个数都有选和不选两种状态，显然就是在一个集合里统计子集的数目，所以显然有 $2 ^ {tot-1}$ 个子集，也就是 $2 ^ {tot - 1}$ 种情况。

然后对于每一个 $x$，记录它满足容斥的哪些条件，然后因为不超过十个从小到大的质数相乘就会超过 $10^8$，所以复杂度是没问题的。

然后因为质数个数极少，可以直接把四种容斥的条件分别编号为 $0$、$1$、$2$、$3$，然后用四进制压缩状态，开一个数组来存这个 $tot$。这个预处理出来就行了。

最后每次询问直接搜一遍状态就可以了。

注意开 `long long`。

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n , g , l , q , x , cntn , cntl[105] , cntg[105] , p[105] , cnt[1000005] , ans , base2[100005]; 
const int mod = 1e9 + 7;
inline void jia(int &x , int y){
	x += y;
	if(x > mod) x -= mod;
}
inline void notjia(int &x , int y){
	x -= y;
	if(x < 0) x += mod;
}
inline int ksm(int a , int b , int mod){
    int res = 1 , base = a % mod;
    while(b){
    	if(b & 1) res = res * base % mod;
    	base = base * base % mod;
    	b >>= 1;
	}
	return res;
}
inline void dfs(int step , int now , int tmp){
	if(step > cntn){
		cnt[tmp]++;
		return ;
	}
	int tot = 0;
	if(now % p[step] == 0){
		while(now % p[step] == 0){
			tot++;
			now /= p[step];
		}
	}
	if(cntg[step] <= tot && tot <= cntl[step]){
		dfs(step + 1 , now , tmp * 4);
	}
	if(cntg[step] <= tot && tot < cntl[step]){
		dfs(step + 1 , now , tmp * 4 + 1);
	}
	if(cntg[step] < tot && tot <= cntl[step]){
		dfs(step + 1 , now , tmp * 4 + 2);
	}
	if(cntg[step] < tot && tot < cntl[step]){
		dfs(step + 1 , now , tmp * 4 + 3);
	}
}
inline void dfs2(int step , int now , int tmp , int f = 1){
	if(step > cntn){
		if(f == 1){
			jia(ans , base2[cnt[tmp] - 1]);
		}
		else{
			notjia(ans , base2[cnt[tmp] - 1]);
		}
		return ;
	}
	int tot = 0;
	if(now % p[step] == 0){
		while(now % p[step] == 0){
			tot++;
			now /= p[step];
		}
	}
	if(cntg[step] <= tot && tot <= cntl[step]){
		dfs2(step + 1 , now , tmp * 4 , f);
	}
	if(cntg[step] <= tot && tot < cntl[step]){
		dfs2(step + 1 , now , tmp * 4 + 1 , f * -1);
	}
	if(cntg[step] < tot && tot <= cntl[step]){
		dfs2(step + 1 , now , tmp * 4 + 2 , f * -1);
	}
	if(cntg[step] < tot && tot < cntl[step]){
		dfs2(step + 1 , now , tmp * 4 + 3 , f);
	}
}

signed main(){
	cin >> n >> g >> l >> q;
	int gg = g , ll = l;
	base2[0] = 1;
	for(int i = 1;i <= 10000;i++) base2[i] = base2[i - 1] * 2 % mod;
	for(int i = 2;i * i <= l;i++){
		if(ll % i == 0){
			p[++cntn] = i;
			while(ll % i == 0){
				cntl[cntn]++;
				ll /= i;
			}
			while(gg % i == 0){
				cntg[cntn]++;
				gg /= i;
			}
		}
	}
	if(ll - 1 > 0) p[++cntn] = ll , cntl[cntn]++ , cntg[cntn] += (gg % ll == 0);
	for(int i = 1;i * i <= l;i++){
		if(l % i == 0){
			if(i % g == 0 && i <= n){
				dfs(1 , i , 0);
			}
			int ii = l / i;
			if(i * i == l) continue;
			if(ii % g == 0 && ii <= n){
				dfs(1 , ii , 0);
			}
		}
	}
	while(q--){
	    scanf("%lld" , &x);
		if(x > n || l % x || x % g){
			puts("0");
			continue;
		}
		ans = 0;
		dfs2(1 , x , 0);
		notjia(ans , 0);
		printf("%lld\n" , ans);
	}
}
```
