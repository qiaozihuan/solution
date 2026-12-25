## 闲话

一个代码没那么长的做法。~~但是调了一个上午。~~

## 思路

首先先考虑 $T=1$ 怎么做，考虑设 $sum_i$ 表示末尾为 $i$ 的方案数，那么对于一盏灯 $x,s$，它的贡献如下： 

$$ans \leftarrow ans+sum_{x-s}+sum_x+1\\
sum_{x+s}\leftarrow sum_{x+s}+sum_x+1\\
sum_x \leftarrow sum_x+sum_{x-s}$$

但是由于这个本质上依然是将路灯分为了往左照与往右照所以会算重，连样例都过不去，观察样例，发现会在形如这样的情况算重：

![](https://cdn.luogu.com.cn/upload/image_hosting/5tp5spt2.webp)

即若干路灯的距离与亮度都相同，他们可以同时向左照也可以同时向右照，只有这一种情况。

于是直接用一个 map 存对于结尾为 $x$ 且每盏灯亮度都是 $s$ 也都往右照的连续段的数量即可，代码如下：

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define maxn 500005
#define mod 1000000007
using namespace std;
int ans,n,x,s,sum[maxn<<1],now0,now1;
map<pii,int> len;
void Mod(int & x){
	if (x >= mod) x -= mod;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> n;
	for (int i = 1;i <= n;i++){
		cin >> x >> s;
		now0 = sum[max(0ll,x-s)]+1,now1 = sum[x]+1;
		Mod(sum[x] += now0),Mod(sum[x+s] += now1);
		Mod(ans += now0-1),Mod(ans += now1);
		Mod(ans += mod-len[{s,x}]),Mod(len[{s,x+s}] += len[{s,x}]+1);
	}
	cout << ans;
	return 0;
}
```

然后就拿到了 $85$ 分，接下来考虑 $T=2$ 的情况。

假设目前为 $x$ 且两个 $s$ 分别是 $s_1,s_2$（默认 $s_1 < s_2$，反过来也同理）

首先先考虑如果我们依旧沿用上面的代码会只能处理左 $s_1$ 右 $s_2$ 的情况，因此要对于重叠路灯特判一个左 $s_2$ 右 $s_1$ 的情况，当然前提是 $s_2\not= s_1$。

但是我们又发现在这种情况下，重叠的路灯会算重：

![](https://cdn.luogu.com.cn/upload/image_hosting/hwxki6e4.webp)

即 $a+s_1=y-x$ 且 $s_2=y-x$，转化一下得：$s_2-s_1=a$ 且 $y-s_1=x+a$，发现这个正好能用我们 $T=1$ 的 map 进行维护，即将重叠灯同时亮视为 $(s_2-s_1,x-s_1)$ 即可。

然后这道题就写完了，时间复杂度 $O(n\log n)$，代码比较简洁：

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define maxn 500005
#define mod 1000000007
using namespace std;
int ans,n,x,s,lstx,lsts,sum[maxn<<1],now0,now1,tmp;
map<pii,int> len;
void Mod(int & x){
	if (x >= mod) x -= mod;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> n;
	for (int i = 1;i <= n;i++){
		cin >> x >> s;
		now0 = sum[max(0ll,x-s)]+1,now1 = sum[x]+1;
		Mod(sum[x] += now0),Mod(sum[x+s] += now1);
		Mod(ans += now0-1),Mod(ans += now1);
		Mod(ans += mod-len[{s,x}]),Mod(len[{s,x+s}] += len[{s,x}]+1);
		if (lstx == x && lsts != s){
			now0 = sum[max(0ll,x-s)],tmp = abs(s-lsts);
			Mod(sum[x+lsts] += now0+1),Mod(ans += now0);
			Mod(ans += mod-len[{tmp,x-min(s,lsts)}]);
			Mod(len[{tmp,x+max(s,lsts)}] += len[{tmp,x-min(s,lsts)}]+1);
		}
		lstx = x,lsts = s;
	}
	cout << ans;
	return 0;
}
```
