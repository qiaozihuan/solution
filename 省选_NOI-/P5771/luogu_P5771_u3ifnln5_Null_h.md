## 前言

最优化问题竟然没有随机化题解。

## 思路

发现是序列最优化问题，并且限制比较神秘，数据范围比较小，于是无脑上随机化。

一般方法是：随机打乱整个序列并做一个假但是简单的贪心。对于这道题而言，每次将序列打乱后贪心的尝试加入每个数，更新答案。做一次的复杂度是 $O(n^2)$ 的，加上卡时可以稳定通过。

当然本题这种方法能取到解的概率相当大，所以适当减少卡时的时间也可以通过，如果能找到幸运种子甚至能抢到最优解。

具体概率不会证，感觉也不太能证的样子？

但是可以感性理解一下。

假设我们现在知道最优序列是什么，那么随机出一个更差的答案则必然存在一个数，其在最优序列中不出现，且最优序列中存在若干数和它互斥，且互斥的数多于它，那么我们取到与它互斥的数的概率更大。而这样的互斥对个数有一个远远达不到的上界 $1000$，当然最优序列很可能不止一种，概率会更大。

于是乱跑两百次也能过。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
double MAXTIME=0.8;
const int N=3010,M=2e5+10;
int n,a[N],p[M],cnt,b[N];
bool is[M];
void pre(){
	for(int i=2;i<=M-10;i++){
		if(!is[i]){
			p[++cnt]=i;
		}
		for(int j=1;j<=cnt&&i*p[j]<=M-10;j++){
			is[i*p[j]]=1;
			if(i%p[j]==0)break;
		}
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	pre();
	cin>>n;
	cnt=0;
	int o=0;
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		if(x==1){
			if(!o)o=1;
			else continue;
		}
		a[++cnt]=x;
	}
	n=cnt;
	int ans=1;
	mt19937 rd(random_device{}());
	while((double)clock()/CLOCKS_PER_SEC<MAXTIME){
		b[1]=a[1];
		cnt=1;
		for(int i=2;i<=n;i++){
			int fl=1;
			for(int j=1;j<=cnt;j++){
				if(!is[a[i]+b[j]]){
					fl=0;
					break;
				}
			}
			if(fl){
				b[++cnt]=a[i];
			}
		}
		ans=max(ans,cnt);
		shuffle(a+1,a+1+n,rd);
	}
	cout<<ans;
	return 0;
}
```
