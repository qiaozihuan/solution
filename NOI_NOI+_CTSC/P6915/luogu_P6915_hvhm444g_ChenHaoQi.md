### 前言
洛谷少有的哈夫曼编码/哈夫曼树的题目，是在复习 CSP 的时候翻到的，ICPC WF 的题目竟然这么冷门。

### 题意
给定 $4$ 种天气的出现概率，要你对 $n$ 天共 $4^n$ 种天气可能各编对应的二进制码，满足互相不为前缀，求所有编码的期望长度。

### 算法
看到编码且互相不为前缀，容易想到 [哈夫曼编码（Huffman Coding）](https://www.luogu.com.cn/problem/B2168)。然而对于本题，直接为 $4^n$ 种天气序列都放入哈夫曼树是不可行的，因为这么做的时间复杂度约为 $O(4^n)$，$n$ 来到 $20$ 时 $4^{20}=2^{40}$，显然会炸。

那么我们需要考虑优化。注意到很多看似不同的序列只有顺序差别，而顺序并不会影响对答案的贡献，于是我们就可以尝试将这些只有顺序差别的序列统一进行计算。

用有序四元组 $(a,b,c,d)$ 表示四种天气分别出现 $a,b,c,d$ 次的序列。易得这类序列单个的贡献 $p=p_{\text {sunny}}^a p_{\text {cloudy}}^b p_{\text {rainy}}^c p_{\text {frogs}}^d$，个数 $cnt=\frac{n!}{a!b!c!d!}$。合并也是简单的。考虑哈夫曼树的合并过程，贡献相同且未被合并的总是被一起合并，那么我们按 $p$ 的值创建小根堆，处理 $(p,cnt)$ 时将 $(2p,cnt/2)$ 插入小根堆并计算贡献即可（若 $p$ 为奇数会多出一个要插回去），这样就省下了 $cnt/2$ 次插入。

由于这样的四元组数量是 $n^3$ 级别的（具体为 $C_{23}^3=1771$），那么时间复杂度就降到 $O(n^3)$，就可以通过本题了。

:::success[AC 代码]
```cpp line-numbers
#include<iostream>
#include<cstdio>
#include<cmath>
#include<queue>
#include<iomanip>
using namespace std;

using pt=pair<double,long long>;
double p[5]; 
long long fac[21];
priority_queue<pt,vector<pt>,greater<pt>> q;

int main(){
	int n;
	cin>>n;
    fac[0]=1;
    for(int i=1; i<=n; i++) fac[i]=fac[i-1]*i;
	for(int i=1; i<=4; i++){
		cin>>p[i];
	}
	for(int a=0; a<=n; a++){
		for(int b=0; b<=n-a; b++){
			for(int c=0; c<=n-a-b; c++){
				int d=n-a-b-c;
				double curp=pow(p[1],a)*pow(p[2],b)*pow(p[3],c)*pow(p[4],d);
				long long cnt=fac[n]/(fac[a]*fac[b]*fac[c]*fac[d]);
				q.push({curp,cnt});
			}
		}
	}
	double ans=0;
	while(q.size()!=1){
		auto [p,cnt]=q.top();
		q.pop();
		if(cnt>1){
			q.push({p*2,cnt/2});
			ans+=p*2*(cnt/2);
			if(cnt&1) q.push({p,1});
		}
		else{
			if(q.empty()) break;
			auto [p2,cnt2]=q.top();
			q.pop();
			q.push({p+p2,1});
			ans+=p+p2;
			if(cnt2!=1) q.push({p2,cnt2-1});
		}
	}
	cout<<fixed<<setprecision(6)<<ans;
	return 0;
}
```
:::
