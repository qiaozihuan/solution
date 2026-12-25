# P8313 [COCI2021-2022#4] Izbori

update 2024.8.30：找到了更优秀的实现，并修正了时间复杂度分析中 $B$ 的最优取值，贴上了新的最优解代码。

介绍一种根号分治的做法，成功~~侥幸~~拿下全谷最优解。

## 题意

求给定序列中有多少个区间有绝对众数。

## 分析

先从部分分开始思考。

### Subtask 1

暴力枚举区间长度和左端点，再开个 map 用于标记区间内数字的出现个数，找一下当前区间是否有绝对众数即可。

时间复杂度：$O(n^{3})$。

实际上有更优秀的暴力能得到更多分，这种做法参考意义不大。

### Subtask 2

使用摩尔投票算法，离散化后暴力枚举区间左右端点，对于同一个左端点 $i$，区间 $[i,j+1]$ 是否有绝对众数就可以由区间 $[i,j]$ 推得。

时间复杂度：$O(n^{2})$。

### Subtask 3

注意到 $a_i$ 的值为 $1$ 或 $2$，所以将值为 $2$ 的位置赋为 $-1$，只要区间和不为 $0$ 即可，所以可以前缀桶维护，时间复杂度 $O(n)$。

### ExSubtask 3

受第 Subtask 3 的启发，我们又得到了一种方法来求解 Subtask 2。

对于每一个 $a_i$ 的值，遍历一遍原数组 $a$，将其中等于 $a_i$ 的值赋为 $1$，其他的赋为 $-1$。

那么其实就是找和大于 $0$ 的区间，等价于求前缀和数组的顺序对，可以用树状数组来写，时间复杂度 $O(n^{2} \log n)$。

### Subtask 4

一个显然的结论，一个出现次数 $T_i$ 的数 $i$ 作为绝对众数的区间长度不超过 $2T_i-1$。

而 ExSubtask 3 的做法的问题在于全部的 $n$ 个数字全都要用 $O(n \log n)$ 的时间复杂度求解一遍。Subtask 2 的做法问题在于枚举右端点不够高效，导致时间被卡到 $O(n^2)$。

~~显然~~可以进行根号分治。

不如应用一下我们刚刚推出的结论，我们令出现次数小于等于 $B$ 的数用 Subtask 2 里的算法，但是不需要在枚举右端点的时候枚举 $n$ 个，而最多只需要找 $2B-1$ 个，时间复杂度 $O(nB)$。令出现次数大于 $B$ 的数跑 ExSubtask 3 里的算法，出现次数大于等于 $B$ 的数有至多 $\lfloor \dfrac{n}{B} \rfloor$ 个，每个 $O(n \log n)$ 的时间，时间复杂度 $O(\dfrac{n^2 \log n}{B})$。

这样进行根号分治，我们就可以做到 $O(nB+\dfrac{n^2 \log n}{B})$ 的总时间复杂度。

注意到 $O(nB)$ 这里省略了 $2$ 倍的常数，而 $O(\dfrac{n^2 \log n}{B})$ 这边树状数组几乎没有常数，所以理论 $B$ 应当取 $\dfrac{17\sqrt{n \log n}}{24}$ 左右时时间复杂度最优。

这样目前跑了一发[全谷最优解](https://www.luogu.com.cn/record/175423696)，比第二名快了一倍。


## AC CODE
```cpp
#include<bits/stdc++.h>
#define ll long long
#define rint register int
using namespace std;
const int N=200005;
int n,B;
int a[N],b[N],T[N],t[N],range;
int sum[N],tree[N],ucl;
ll res=0;
inline int read(){
	int ans = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9'){
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9'){
		ans = (ans<<3)+(ans<<1) + (ch ^ 48);
		ch = getchar();
	}
	return ans;
}
void write(long long n){
	if (n >= 10) write(n / 10);
	putchar(n % 10 + '0');
}
int lowbit(int x){
	return x&(-x);
}
inline void update(int x){
	for(rint i=x;i<=ucl;i+=lowbit(i)){
		tree[i]++;
	}
}
inline int query(int x){
	int cnt=0;
	for(rint i=x;i;i-=lowbit(i)){
		cnt+=tree[i];
	}
	return cnt;
}
void sol_great(int x){
	for(rint i=0;i<=n+3;i++){
		sum[i]=tree[i]=0;
	}
	int mx=0,mn=0;
	for(rint i=1;i<=n;i++){
		if(a[i]==x){
			sum[i]=sum[i-1]+1;
		}else{
			sum[i]=sum[i-1]-1;
		}
		mx=max(mx,sum[i]);
		mn=min(mn,sum[i]);
	}
	ucl=mx-mn+1;//保证为正整数，树状数组好写 
	for(rint i=0;i<=n;i++){
		sum[i]=sum[i]-mn+1;
	}	
	update(sum[0]);
	for(rint i=1;i<=n;i++){
		res+=query(sum[i]-1);
		update(sum[i]);
	}
}
inline void sol_less(){
	for(rint i=1;i<=n;i++){
		int lead_vote=0,id=0;
		for(rint j=i;j<=n&&j<i+range*2;j++){
			t[a[j]]++;
			if(id==a[j]){
				lead_vote++;
			}else if(lead_vote){
				lead_vote--;
			}else{
				id=a[j],lead_vote=1;
			}
			if(T[id]<=B&&t[id]>(j-i+1)/2){
				res++;
			}
		}
		for(rint j=i;j<=n&&j<i+range*2;j++){
			t[a[j]]--;
		}
	}
}
int main(){
	n=read();
	B=sqrt(n*log2(n))*17/24;
	for(rint i=1;i<=n;i++){
		a[i]=read();
		b[i]=a[i];
	}
	sort(b+1,b+1+n);
	int len=unique(b+1,b+1+n)-b-1;
	for(rint i=1;i<=n;i++){
		a[i]=lower_bound(b+1,b+len+1,a[i])-b;
		T[a[i]]++;
	}
	for(rint i=1;i<=len;i++){
		if(T[i]>=range&&T[i]<=B){
			range=T[i];
		}
	}
	for(rint i=1;i<=len;i++){
		if(T[i]>B){
			sol_great(i);
		}
	}
	sol_less();
	write(res);
	return 0;
} 
```
