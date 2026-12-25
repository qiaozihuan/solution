## 题意

你有若干个数 $f_1,f_2,\cdots$，其中 $f_i$ 表示第 $i$ 个斐波那契数。要从中选若干个数（可重复选取）$x_1,x_2,\cdots,x_k$，满足：

$$
\bigoplus_{i=1}^{k} x_i=n
$$

$$
\sum_{i=1}^{k} x_i=m
$$

你需要最小化 $k$。如果无解，输出 $-1$。

## 题解

首先 $x_i\le m\le 10^{12}$。只有不超过 $60$ 个不同的 $f_i$。

处理第一个条件，想到线性基。只需要把 $f_i$ 依次插进去，插入失败的留下来当自由变量就可以枚举出来所有方案（枚举每个自由变量选或不选）。作为线性基的数和作为自由变量的数是能预处理的。

为了满足第二个条件，我们记第一个条件得到的数的和为 $s$，我们需要一个异或和为 $0$、和为 $m-s$ 的方案。异或和为 $0$ 可以由限制一个数只能出现偶数次得到，那么我们需要选最少的数，使得和为 $\frac{m-s}{2}$。根据经典结论，按候选从大到小贪心选数即可。注意选数可以重复。

现在计算时间复杂度。假设 $n,m$ 同阶，一共有 $\log_{\phi}n$ 个数，其中 ${\log_{\phi}n}-\log_{2} n$ 个为自由变量，一次插入线性基、两类查询的复杂度均为 $O(\log n)$，因此总的时间复杂度为 $O(2^{\log_{\phi}n-\log_{2}n}\log n)=O(n^{{\log_{\phi}2}-1}\log n)<O(\sqrt{n}\log n)$。能够通过。

注意判无解。容易发现只要 $\frac{m-s}{2}$ 不为非负整数，就无法更新答案。如果答案没有被更新过就为无解。

代码（省略打表的内容）：

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr long long f1[]={...};
constexpr long long f2[]={...};
constexpr long long f[]={...};
constexpr int s1=sizeof(f1)/sizeof(long long),s2=sizeof(f2)/sizeof(long long),s3=sizeof(f)/sizeof(long long);
long long d[64];
long long pos[64];
bool insert(int i,long long x){
	long long cur=(1ll<<i);
	for(int i=63;i>=0;i--){
		if(x>>i&1){
			if(d[i]==0){
				d[i]=x;
				pos[i]=cur;
				return true;
			} else{
				x^=d[i];
				cur^=pos[i];
			}
		}
	}
	return false;
}
long long query(long long x){
	long long ans=0;
	for(int i=63;i>=0;i--){
		if(x>>i&1){
			ans^=pos[i];
			x^=d[i];
		}
	}
	return ans;
}
int ff(long long x){
	int ans=0;
	for(int i=s3-1;i>=0;i--){
		while(x>=f[i]){
			x-=f[i];
			ans++;
		}
	}
	return ans;
}
long long n,m;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	for(int i=0;i<s1;i++){
		insert(i,f1[i]);
	}
	cin >> n >> m;
	int ans=INT_MAX;
	for(int i=0;i<(1<<s2);i++){
		long long t=n,t2=m;
		int pc=0;
		for(int j=0;j<s2;j++){
			if(i>>j&1){
				t^=f2[j];
				t2-=f2[j];
				++pc;
			}
		}
		long long p=query(t);
		for(int j=0;j<s1;j++){
			if(p>>j&1){
				t2-=f1[j];
				++pc;
			}
		}
		if(t2<0 || (t2&1))	continue;
		ans=min(ans,pc+2*ff(t2>>1));
	}
	cout << (ans==INT_MAX?-1:ans);
	return 0;
}
```
