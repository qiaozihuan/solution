## 题目

[题目](https://loj.ac/p/2848)。

## 分析

考虑使用操作次数 $O(n\log_2n)$ 的方法。

可以从前往后枚举第 $i$ 位，然后在当前排列中找到 $i$ 的位置。此时就需要将数 $i$ 移动到第 $i$ 位上。普通做法使用冒泡排序交换相邻位；更巧妙的方法是，依靠题目性质，选定一个区间使得 $i$ **恰好位于区间内的奇数位上**，那么我们就可以令 $i$ 的下标（将近）折半。假设当前数 $i$ 位于 $p$，我们只需要考虑 $[p,i]$ 或者 $(p,i]$ 两种情况。

这样~~在考场就~~可以得到 80 pts。

考虑优化：

-   考虑**倒着交换**，也就是将区间分裂并奇偶合并。
    
    此时我们就需要从 $1\sim n$ 的排列变为给定的排列。策略也就变成了倒着枚举 $i$ ，并且在选取区间长度的时候要保证 $i$ **位于区间的前半段**。
    
    注意到正着交换和倒着交换的花费次数并不相同，表格很好地展示了这一点：
    
    | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | 4 | 3 | 3 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
    | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 3 | 3 | 3 | 3 | 2 | 2 | 1 | 0 |
    
    第一行给出了倒着操作时各位到 16 的最小步数，第二行给出了正着操作时 16 到各位的最小步数。发现倒着操作的常数远小于正着操作。
    
-   为了避免出题人构造数据使得步数爆炸，我们需要对初始序列进行随机化。随便操作 100 次就好了。

## 代码

```
#include<bits/stdc++.h>
using namespace std;
const int N = 3100, M = 15000;
ll read(){ll x=0,f=1;char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9')x=x*10+ch-'0',ch=getchar();return x*f;}
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count()); 
int n, _[N], a[N], b[N], ans[2][M], cnt;
void work(int l, int r){
	ans[0][cnt] = l; ans[1][cnt++] = r;
	memcpy(b+l, a+l, r-l+1<<2);
	int p = l;
	for(int i = l+1;i <= r;i += 2) a[i] = b[p++];
	for(int i = l;i <= r;i += 2) a[i] = b[p++];
}
int main(){
	n = rd();
	for(int i = 1;i <= n;++ i) _[read()] = i;
	do { cnt = 0;
		memcpy(a, _, n+1<<2);
		for(int i = 0;i < 60;++ i){
			int l = rng() % n + 1, r = rng() % n + 1;
			if(l > r) swap(l, r);
			if(l == r) continue;
			work(l, r);
		}
		for(int i = n;i;-- i) if(a[i] != i){
			int p = i;
			while(a[p] != i) -- p;
			while((p<<1)<=i) work(1, p<<=1);
			if(p != i) work(2*p-i+1, i);
		}
	} while(cnt > 6000);
	printf("%d\n", cnt);
	for(int i = cnt-1;~i;-- i) printf("%d %d\n", ans[0][i], ans[1][i]);
}
```
