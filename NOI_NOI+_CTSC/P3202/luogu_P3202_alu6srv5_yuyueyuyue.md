# 题解：P3202 [HNOI2009] 通往城堡之路

## 题目大意

给定序列 $h_1,h_2,\dots,h_n$，$h_1$ 和 $h_n$ 固定不能修改。可以修改中间每个位置的高度，修改一个单位花费 $1$ 金币。要求修改后的序列满足相邻元素的绝对值差 $\le d$，求最小总花费；无解输出 `impossible`。

## 解题思路
这题可以首先考虑无解的情况，相邻两个点最大差值为 $d$，那么 $|a_1-a_n| \le (n-1) \times d$，若不符合该关系，则输出 `impossible`。

在有解的情况下，如果直接在原数组 $a$ 上进行加减操作，很难判断答案是否最优，于是考虑构造数组 $b$，初始赋值满足 $b_1=a_1$，$b_{i+1}=b_i-d$。那么题目就转化为了：通过改变 $b$ 中的数字且相邻两数相差不超过 $d$ 的前提下，求出 $\sum_{i=1}^n |a_i - b_i|$ 的最小值。

接下来考虑如何贪心（本题关键）。很明显，我们在构造数组 $b$ 时，所有点的值都是该店能跳到的最小值，所以此时我们可以对数列的后缀进行抬升。对于每个后缀，我们需要记录以下信息。

- 如果对该后缀进行增值操作，使 $|a_i - b_i|$ 减小的个数与增大的个数差 $sum$。
- 维持上述的个数差所能增加的最大值 $minn$，也就是 $min_{i=l}^n (a_i-b_i)$，同时 $b_i < a_i$。

在遍历每个后缀的时候，记录所有后缀中 $sum$ 的最大值 $maxn$、该最大值所对应的后缀起点 $pos$ 与此时增加的值 $add$。但要注意此处 $add$ 要与 $b_{pos-1}+d-b_{pos}$ 取小值，防止相邻的 $b$ 值差值不超过 $d$。

在不断的抬升后，最后当 $b_n=a_n$ 的时候结束循环，然后计算答案。

::::success
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5005,inf=9e18;
int T,n,d,a[N],b[N];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n>>d;
		for(int i=1;i<=n;i++) cin>>a[i];
		if(abs(a[1]-a[n])>d*(n-1)){
			cout<<"impossible\n";
			continue;
		}
		b[1]=a[1];
		for(int i=2;i<=n;i++) b[i]=b[i-1]-d;
		while(a[n]!=b[n]){
			int sum=0,pos=0,maxn=-inf,minn=inf,add=0;
			for(int i=n;i>1;i--){
				if(b[i]<a[i]){
					sum++;
					minn=min(minn,a[i]-b[i]);
				}else sum--;
				if(sum>maxn&&b[i]-d!=b[i-1]){
					maxn=sum;
					pos=i;
					add=minn;
				}
			}
			add=min(add,b[pos-1]+d-b[pos]);
			for(int i=pos;i<=n;i++) b[i]+=add;
		}
		int ans=0;
		for(int i=2;i<n;i++) ans+=abs(b[i]-a[i]);
		cout<<ans<<'\n';
	}
	return 0;
}
```
::::

## 总结与反思
这道题目难点在于构造新数组 $b$，通过抬升后缀的方式进而得到答案，是一道很有价值的好题。
