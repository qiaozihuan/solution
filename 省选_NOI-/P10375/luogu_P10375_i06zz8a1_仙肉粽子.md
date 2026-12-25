# 题解：P10375 [AHOI2024 初中组] 计数

双倍经验：[P8386](https://www.luogu.com.cn/problem/P8386)

## 闲谈

作者太菜了，花了 3h 只切了 T1,2,3，然后干了 1h 喜得 10pts，现在才开始老老实实补做。

## 思考

### 10pts：暴力最光荣！

超普通的 dfs 套 dfs，应该不用说了。

```cpp
#include<bits/stdc++.h>
#define rep(i,s1,s2,s3) for(i = s1;i <= s2;i += s3)
#define r(i,s1,s2,s3) for(i = s1;i >= s2;i -= s3)
#define ull unsigned ll
#define inf 0x7f7f7f7f
#define ll long long
using namespace std;
const ll mod = 1e9 + 7;
ll n,m,ans,a[3010];
bool check(ll x,ll s){
	if(x > n) return 0;
	if(x == n) return s == a[n];
	bool f = 0;
	if(a[x] == s){
		f |= check(x + 1,s);
		f |= check(x + 2,a[x + 1]);
	}else f |= check(x + 1,s);
	return f;
}
void dfs(ll x){
	if(x > n){
		ans += check(2,a[1]);
		return ;
	}
	ll i;
	rep(i,1,m,1){
		a[x] = i;
		dfs(x + 1);
	}
}
int main(){
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    //freopen("d.in","r",stdin);
    //freopen("d.out","w",stdout);
	cin>>n>>m;
	dfs(1);
	cout<<ans;
    return 0;
}
```

### 20 至 30pts：暴力之花！

暴力还是要玩点技巧的，~~但是我不会玩~~。

因为小可可每次会选择两个颜色相同的糖果，把它们以及它们之间的所有糖果吃掉。所以只要串符合 `x......x` 就可以被吃掉，拼接起来也可以，记录哪里到哪里是符合这样的串，让这些串拼在一起，在最后乘上 $m^x$ 就行了。

~~代码就不放（xie）了。~~

### 100pts：正解！

现在是正（wai）经（men）推（xie）导（dao）过程！

显然 `x......x` 是符合的串，然后我们假设存在如下串：

``
x1...x1x2...x2x3...x3......xn...xn
``

显然，这个串合法，而且所有合法串都是如此。

我们假设有如下串：

``
x1...x1x2...x2x3...x3......xn...
``

1. 在末尾添加 $x_1$，可以吃完。

2. 在末尾添加 $x_2$，先吃 `x1...x1`，然后就可以吃完。

3. 在末尾添加 $x_3$，先吃 `x1...x1`，再吃 `x2...x2`，然后就可以吃完。

4. 省略一下

5. 在末尾添加 $x_n$，先吃 `x1...x1`，再吃 `x2...x2` ……，再吃 `xn-1...xn-1`，然后就可以吃完。

所以，我们证明，只要在末尾添加 $x_1$ 到 $x_n$ 任意一个，就可以使得这个串变得合法。

设 ${dp}_{i,j,0/1}$，$i$ 代表有多长，$j$ 代表上面的 $x_n$ 的 $n$，$0/1$ 代表是否是合法串。

那么，我们就可以得出如下公式：

$$
{dp}_{i,j,0} = {dp}_{i - 1,j,0} \times ( m - j ) + {dp}_{i - 1,j - 1,1} \times ( m - j + 1 )\\

{dp}_{i,j,1} = {dp}_{i - 1,j,0} \times j + {dp}_{i - 1,j,1} \times j
$$

那么，我们就可以亮出那~~无敌的，勇敢的，性感的，神秘的，迷人的，神气的，勤勉的，强势的，华丽的，激情的，可怕的，漂亮的，强大的灰色王子左特~~代码了！

```cpp
#include<bits/stdc++.h>
#define rep(i,s1,s2,s3) for(i = s1;i <= s2;i += s3)
#define r(i,s1,s2,s3) for(i = s1;i >= s2;i -= s3)
#define ull unsigned ll
#define INF 0x7f7f7f7f
#define ll long long
using namespace std;
const int P = 1e9 + 7;
int n,m,ans,dp[3010][3010][2];
int main(){
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
#ifdef ONLINE_JUDGE
#else
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    cin>>n>>m;
    int i,j;
    dp[1][1][0] = m;
    rep(i,1,n,1) rep(j,1,i,1){
        dp[i][j][0] = (dp[i][j][0] + dp[i - 1][j][0] * (m - j)) % P;
        dp[i][j][0] = (dp[i][j][0] + dp[i - 1][j - 1][1] * (m - j + 1)) % P;
        dp[i][j][1] = (dp[i][j][1] + dp[i - 1][j][0] * j) % P;
        dp[i][j][1] = (dp[i][j][1] + dp[i - 1][j][1] * j) % P;
    }
    rep(i,1,n,1) ans = (ans + dp[n][i][0]) % P;
    cout<<ans;
    return 0;
}
```
