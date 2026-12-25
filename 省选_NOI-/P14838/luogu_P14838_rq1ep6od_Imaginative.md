前提：THUPC 我的队友去参加 florr 竞赛了导致我一个人孤军奋战最后遗憾离场。本题赛时想到正解但是由于小细节写错了导致 T 掉，而且最后三分钟内很想交代码但是服务器炸了。

# 正文
原序列构成环，容易想到对环进行奇偶分析（没想到也没关系），手模一下构造过程。

数的位置在环中不重要，因此给定的数当它为第一个数。

我们要使最后的结果是 $2$ 的奇数次幂，则连乘的数中不能包含其它因子。考虑一种构造方式：
$$a_1=m,a_2=2^{k_1}-m$$
若把 $a_2$ 当作整体，容易想到后一项可以表示为 $a_3=2^{k_2}-a_2$，也可以看出来 $k$ 不断减少。因为 $a$ 是正整数序列所以 $\min k_i=1$，$\min a_i=1$。当然如果 $a_i$ 减到中途已经是 $2$ 的次幂那就没必要减到 $1$ 了，随后加回去就 OK 了。

因此我们只要构造出来形如
$$a_1=m,a_2=2^{k_1}-m,a_3=2^{k_2}-a_2~...~(a_i=min)~...~a_n=a_2$$
即除开第一项之外剩余项关于 $a_i$ 对称即可，但是注意现在的次幂数是等于 $\sum k$ 的。

而又因为对称性最后求出来的次幂数一定是偶数（仔细观察发现个数也是偶数），处理方法就是把最小值在中间复制一遍即可。
:::info[不懂的可以看这个例子]
$$a_1=5,a_2=3,a_3=1,a_4=1,a_5=3$$
:::
上述方法不严谨证明 $n$ 为偶数无解，若希望严谨证明可使用数学归纳法和反证法（详见其它题解），文末会给出 AI 的证明。

那现在的问题就是如何将长度最小化，显然每次最小化 $k$ 的值即可。找到第一个大于等于这个数的 $2$ 次幂，这样能够得到 $m$ 它最少需要的序列长度。单次找是 $O(\log m)$ 的，$T$ 次询问就是 $O(T\log m)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int t,n,m;
int qpow(int n,int k){
	int res=1;
	while(k){
		if(k&1) res*=n;
		n*=n;
		k>>=1;
	}
	return res;
}
int mul[100];
int get(int m){
	if(m==1) return 1;
	int k=(int)log2(m)+1;
	return get(mul[k]-m)+2;
}
int tt=100;
int get2(int m){
	int k=(int)log2(m);
	if(m==mul[k]&&k%2==0) return 1;
	if(m==mul[k]&&k%2==1) return -1;
	k++;
	int res=get2(mul[k]-m);
	if(res==-1) return -1;
	return res+2;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	for(int i=0;i<=63;i++) mul[i]=qpow(2,i);
	cin>>t;
	while(t--){
		cin>>n>>m;
		if(n%2==0) cout<<"NO\n";
		else if(n==1){
			int p=log2(m);
			if(m!=qpow(2,p)){
				cout<<"NO\n";
			}
			else if(p%2==0){
				cout<<"YES\n";
			}
			else cout<<"NO\n";
		}
		else{
			if(m==1){
				cout<<"YES\n";
				continue;
			}
			if(m%2==1){
				int mxn=get(m);
				if(n>=mxn) cout<<"YES\n";
				else cout<<"NO\n";
			}
			else{
				int mxn=get2(m);
				if(n>=mxn&&mxn!=-1) cout<<"YES\n";
				else cout<<"NO\n";
			}
		}
	}
	return 0;
}
```
## 插一嘴
赛时我把
```cpp
int res=get2(mul[k]-m);
if(res==-1) return -1;
return res+2;
```
写成
```cpp
if(get2(qpow(2,k)-m)==-1) return -1;
return get2(qpow(2,k)-m)+2;
```
遗憾 T 飞
## 附件
**from deepseek:**
![](https://cdn.luogu.com.cn/upload/image_hosting/kt08rqdy.png)
