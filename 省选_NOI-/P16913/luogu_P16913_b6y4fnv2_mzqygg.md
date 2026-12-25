[题目](https://www.luogu.com.cn/problem/P16913)

题意很简洁也很好理解，在此不多加赘述。

由题面可知，$R(k) = \underbrace{111\ldots1}_{k \text{ 个 }}$，是个很有规律的数字。直接判断大数能否被 $R(k)$ 整除不太方便，因此我们做等价变形：令 $f(k) = 9R(k)$，此时 $f(k) = \underbrace{999\ldots9}_{k \text{ 个 }}=10^k-1$。

根据正整数对 $10^k-1$ 取模的性质：将数字 $x$ 从最低位开始划分为若干个长度为 $k$ 的子段，所有子段数值之和记为 $S$，则 $x \equiv S \pmod{f(k)}$。因此 $f(k) \mid x$ 的充要条件就是子段和 $S$ 是 $f(k)$ 的倍数。

::::success[该性质证明：]
设 $x$ 从低位至高位按每 $k$ 位分段后的值为 $a_0,a_1,\dots,a_m$，则：
$$x = a_0\cdot 10^{0k}+a_1\cdot 10^{1k}+a_2\cdot 10^{2k}+\dots+a_m\cdot 10^{mk}$$
由同余性质可知 $10^k \equiv 1 \pmod{10^k-1}$，因此 $10^{tk}\equiv 1^t=1$，代入得：

$$x \equiv a_0+a_1+a_2+\dots+a_m = S \pmod{10^k-1}$$

::::

现在我们已经将问题转化为了求满足 $S \equiv 0 \pmod{f(k)}$ 的最大 $k$ 值。令 $S = t\cdot f(k)$，我们可以从小到大枚举倍数 $t$ 进行判定。

下文令 $|N| = n$，

继续观察，一个长度为 $k$ 的子段数值最大为 $10^{k}-1 = f(k)$；整个 $9N$ 最多可以划分出 $\left\lceil \dfrac{n}{k}\right\rceil$ 段，因此总和 $S \le \left\lceil \dfrac{n}{k}\right\rceil \cdot f(k)$。结合 $S = t \cdot f(k)$，可以推出 $t$ 的上界不会超过 $\left\lceil \dfrac{n}{k}\right\rceil$。

枚举所有 $k$ 的总复杂度为：

$$\sum_{k=1}^{n} \frac{n}{k} = O(n\log n)$$

我们需要快速求取每一段区间内数字的值，使得求和与判断操作在常数时间内完成，于是想到使用哈希：预处理 $10^{i}$ 和 $10^{-i}$ 构造哈希，区间取值 $O(1)$，即可在 $O(n\log n)$ 内通过本题。

具体实现：外层循环从 $n$ 开始倒序枚举 $k$，保证最先循环到的即为最大答案；内层先计算 $9N$ 按照长度 $k$ 分段后的所有子段累加和，再从小到大枚举倍数 $t$，通过哈希判断 $S = t\cdot f(k)$ 是否成立，一旦满足则记录答案并直接退出。

注意点：存储 $9N$ 数位的数组每轮都需要清空；哈希做减法运算时需要加上模数（本题使用单个模数即可通过）。

::::success[AC code]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int mod=1e9+7;
const int N=5e5+10;
int t,n,a[N],b[N],h[N],f[N],f1[N],f2[N],tmp,tot,ans,r,ok;
string s;
int qpow(int a,int b){
	int res=1;
	while(b){
		if(b&1)res=res*a%mod;
		b>>=1;
		a=a*a%mod;
	}
	return res;
}
int calc(int l,int r){
	return (h[r]-h[l-1]+mod)*f2[l]%mod;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	f1[0]=f2[0]=1;
	tmp=qpow(10,mod-2);
	for(int i=1;i<=N-10;i++){
		f1[i]=f1[i-1]*10%mod;
		f2[i]=f2[i-1]*tmp%mod;
	}
	cin>>t;
	while(t--){
		cin>>s;
		n=s.size();
		ok=0;
		ans=1;
		for(int i=1;i<=n+10;i++)f[i]=0;
		for(int i=0;i<n;i++)f[i+1]=s[i]-'0';
		reverse(f+1,f+n+1);
		for(int i=1;i<=n;i++)f[i]*=9;
		for(int i=1;i<=n;i++){
			f[i+1]+=f[i]/10;
			f[i]%=10;
		}
		if(f[n+1])n++;
		for(int i=1;i<=n;i++)h[i]=(h[i-1]+f[i]*f1[i]%mod)%mod;
		for(int k=n;k>=1;k--){
			tot=0;
			for(int j=1;j<=n;j+=k){
				r=min(j+k-1,n);
				tot=(tot+calc(j,r))%mod;
			}
			if(tot==0){
				ans=k;
				break;
			}
			for(int t=1;t<=n/k+1;t++){
				if(tot==t*(f1[k]-1)%mod){
					ok=1;
					ans=k;
					break;
				}
			}
			if(ok)break;
		}
		cout<<ans<<'\n';
	}
	return 0;
}
```
