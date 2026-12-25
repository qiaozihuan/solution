## 题意
给定数组 $a$ 以及两个整数 $d$，$r$，每次选定一个区间 $[l,r]$ 使得 $\sum_{i=l}^r a_i\equiv r\pmod d $，之后得到 $\lfloor \frac{\sum_{i=l}^r a_i}{d} \rfloor $ 分并删除该区间，随后将左右两边的区间并起来。不断执行此操作，求最终最大得多少分。
## 解法
我们可以观察到，由于选定区间有 $\sum_{i=l}^r a_i\equiv r\pmod d $，所以 $\lfloor \frac{\sum_{i=l}^r a_i}{d} \rfloor =\frac{\sum_{i=l}^r a_i-r}{d} $，所以一个被删了 $x$ 次，被删数总和为 $S$ 的区间最终得分是 $\frac{S-xr}{d}$，因此对于一段区间，我们删的越少越好。

由于一个区间和固定的区间最少被删次数是一定的，所以我们预处理 $fir$ 表示区间和是 $sum$ 的数组最少被删 $fir_{sum}$ 次，也就是说它存的是整数 $x$ 使得 $xr\equiv sum \pmod d$，其中元素规定必须不超过 $n$，超过了就没意义了，因此我们考虑直接枚举 $[1,n]$ 之内的整数来求出当 $fir$ 的值为当前整数时对应的下标。注意到 $d$ 比较大，够呛能开下，所以考虑使用 `unordered_map`。之后我们维护 $could$ 数组表示区间是否可以被完全删去。单独的 $could$ 不好维护，考虑维护 $mx$ 数组来表示在区间内操作最多删多少次。

由于删除次数具有向下单调性，即如果一个区间 $[i,j]$ 可以被删 $mx_{i,j}$ 次，那么放弃最后的几次删除操作，可以发现它一定可以被删 $mx_{i,j}-1,mx_{i,j}-2 \dots 1,0$ 次，因此无需额外维护其他量。

使用区间 dp 维护 $mx$。首先，常规转移 $mx_{i,j}=\max_{k=i}^{j-1} (mx_{i,k}+mx_{k+1,j})$，设当前区间的区间和是 $S$，如果 $fir_{S \bmod d}$ 存在且 $mx_{i,j}\ge fir_{S \bmod d}-1$，则把 $mx_{i,j}$ 更新为 $\max(mx_{i,j},fir_{S \bmod d})$ 并把 $could_{i,j}$ 设为 $1$，因为当区间内部能至少进行 $fir_{S \bmod d}-1$ 次操作，那么可以把最后一次操作用作删掉整个数组，之后操作次数变为 $fir_{S \bmod d}-1$。

最后我们处理出来了哪些区间可以被删掉，而区间内部分数是可以用 $fir$ 计算的，所以我们可以处理 $ans_i$ 表示使用 $[1,i]$ 的数最多得多少分，可以由 $ans_{i-1}$（不用当前数）和 $\max_{j=2}^i( ans_{j-1}+score_{i,j})\times could_{i,j}$ 转移，$score$ 需要代码内计算~~我懒得展开了~~。

求 $could$ 与 $mx$ 的时间复杂度是 $O(n^3)$，最后统计答案是 $O(n^2)$，所以是 $O(n^3)$ 的。
## 代码
本人马峰很烂，谨慎观看。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
#define lint __int128
int n,d,r,a[505],sum[505],mx[505][505],ans[505];
unordered_map<int,int> fir;
bool could[505][505];
signed main(){
	cin.tie(0);
	cout.tie(0);
	ios::sync_with_stdio(0);
	cin>>n>>d>>r;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		sum[i]=sum[i-1]+a[i];
	}
	for(int i=1;i<=n;i++){
		int k=i*r%d;
		if(!fir[k]) fir[k]=i;
	}
	for(int len=1;len<=n;len++){
		for(int i=1;i+len-1<=n;i++){
			int j=i+len-1;
			for(int k=i;k<j;k++){
				mx[i][j]=max(mx[i][j],mx[i][k]+mx[k+1][j]);
			}
			int ent=(sum[j]-sum[i-1])%d;
			if(mx[i][j]+1>=fir[ent]&&fir[ent]!=0) {
				could[i][j]=1;
				mx[i][j]=max(mx[i][j],fir[ent]);
			}
		}
	}
	for(int i=1;i<=n;i++){
		ans[i]=ans[i-1];
		for(int j=1;j<=i;j++){
			if(could[j][i]){
				ans[i]=max(ans[i],ans[j-1]+(sum[i]-sum[j-1]-r*fir[(sum[i]-sum[j-1])%d])/d);
			}
		}
	}
	cout<<ans[n]<<'\n';
	return 0;
}

```
