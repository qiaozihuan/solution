# [CTSC2017] 密钥 题解
## 题目描述
本题要求解决关于一个特定排列的字符串（密钥）的三个问题。密钥是一个长度为 $ n = 2k + 1 $ 的字符串，包含 1 个字母 X、k 个字母 A 和 k 个字母 B。密钥可以按顺时针排成一个圈。题目定义了“强的”字母 A 的概念，并提出了密钥的“特征值”定义。基于这些定义，需要解决三个问题：给定 A 或 B 的位置，求特定特征值时的 X 位置。
## 题目分析

将 $A$ 记为 $1$，$B$ 记为 $-1$，则特征值转化为从 $X$ 开始前缀和大于 $0$ 的 $A$ 的个数。

若直接枚举 $X$ ，暴力地去统计前缀和大于 $0$ 的 $A$ 的个数，时间复杂度为 $O(n^2)$。

不难想到 $O(1)$ 维护当 $X$ 移动到下一位时，特征值的变化。

先以原序列顺序处理一遍前缀和。

每次$X$移动到下一位时，由于对整个序列加减是不优的，所以不难想到只需改变比较的基准值就可以。

维护前缀和大于 $X$ 的前缀和的 $A$ 的个数。只需开个桶就可以 $O(1)$ 维护当 $X$ 移动到下一位时，特征值的变化。

那么当特征值为 $1$ 和 $S$ 时标记一下当前的位置。

思考询问3，发现在这种情况下，特征值恰好等于 $\text{k-now}$ 。 (其中 $\text{now}$ 为现在的特征值)

同样标记一下即可。

时间复杂度 $O(n)$。

### 时间复杂度
整个算法的时间复杂度为 $ O(n) $，因为每个位置只需遍历一次。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int p[20000005];
int seed, n, k, S;
int getrand() {
	seed = ((seed * 12321) ^ 9999) & 32767;
	return seed;
}
void generateData() {
	cin>>k>>seed>>S;
	int t = 0;
	n = k * 2 + 1;
	memset(p, 0, sizeof(p));
	for( int i = 1; i <= n; ++i ) {
		p[i] = (getrand() >> 7) & 1;
		t += p[i];
	}
	int i = 1;
	while( t > k ) {
		while ( p[i] == 0 ) ++i;
		p[i] = 0;
		--t;
	}
	while( t < k ) {
		while( p[i] == 1 ) ++i;
		p[i] = 1;
		++t;
	}
}
int sum[40000005];
// bool flag[20000005];
int ans1,ans2,ans3;
int main() {
    cin.tie(0),cout.tie(0),ios::sync_with_stdio(0);
    // freopen("data.in","r",stdin);
    // cin>>k>>S;
    // n=k*2+1;
    // for(int i=1;i<=n;i++){
    //     cin>>p[i];
    // }
	generateData();
    // for(int i=1;i<=k;i++){
    //     flag[p[i]]=1;
    // }
    int now=0;
    for(int i=1;i<=n;i++){
        if(p[i]){
            now++;
        }
        else{
            now--;
        }
        sum[n+now]+=p[i];
    }
    int cnt=0;
    for(int i=1;i<=n;i++){
        cnt+=sum[i+n];
    }
    int last=1;
    // cout<<cnt<<endl;
    for(int i=1;i<=n;i++){
        if(p[i]){
            now++;
        }
        else{
            now--;
        }
        if(last>now+2){
            cnt+=sum[n+now+2];
        }
        else if(last<now+2){
            cnt-=sum[n+last];
        }
        if(cnt==0&&!p[i]){
            ans1=i;
        }
        if(cnt==S&&!p[i]){
            ans2=i;
        }
        if(cnt==k-S&&!p[i]){
            ans3=i;
        }
        if(ans1&&ans2&&ans3){
            break;
        }
        // cout<<cnt<<endl;
        sum[n+now+1]-=p[i];
        sum[n+now]+=p[i];
        last=now+2;
    }
    cout<<ans1<<endl<<ans2<<endl<<ans3<<endl;
	return 0;
}
```
