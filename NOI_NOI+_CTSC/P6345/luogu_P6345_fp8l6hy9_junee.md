# P6345 题解

## 题目分析

首先，我们很容易知道答案最大为 $NH$，$H$ 为最大高度，所以最多有 $NH$ 个答案，这点容易看出。

发现本题只需要考虑存在性问题，很容易想到可以用 01dp 来做。即如果可以接 $x$ 的水量，若可以多接 $y$ 的水，则水量 $x+y$ 也存在。 

我们可以每次从小到大插入柱子，然后按顺序转移，枚举水量，枚举能使此根柱子上有多少水量即可。

时间复杂度为 $O(\frac{n^2 H^2}{64})$。

## Code

```
#include<iostream>
#include<iomanip>
#include<cstring>
#include<algorithm>
#include<cmath>
#include<random>
#include<chrono>
#include<bitset>
#include<unordered_map>
using namespace std;
mt19937_64 rnd(chrono::steady_clock::now().time_since_epoch().count());
typedef long long LL;
const int N=2e3+10,H=60;
int a[N],n,b[H],mx=0;
bitset<N*H>f[N];
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i],b[a[i]]++,mx=max(mx,a[i]);
    sort(a+1,a+1+n);
    b[mx]--;
    f[0][0]=1;
    for(int i=1;i<n;i++){
		for(int j=1;j+a[i]<=50;j++)
			if(b[a[i]+j])f[i]|=(f[i-1]<<j);
		f[i]|=f[i-1];
	}
	for(int i=0;i<=n*50;i++)
		if(f[n-1][i])
			cout<<i<<' ';
}
```
