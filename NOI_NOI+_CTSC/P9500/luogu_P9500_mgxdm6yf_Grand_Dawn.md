[题目链接](https://www.luogu.com.cn/problem/P9500)。

很有意思的构造题。

这里提供一种思路：

以下定义 $\operatorname{rev}(x)$ 表示为数 $x$ 反转之后的结果，$\operatorname{len}(x)$ 表示为数 $x$ 的长度（数字的个数）。

考虑将答案认为是 $p=998,244,353x$ 和 $q=a+998,244,353y$ 拼在一起。

首先考虑正写 $\equiv a(\bmod\  998,244,353)$ 的条件，发现显然成立。

接着考虑反写 $\equiv b(\bmod\  998,244,353)$ 的条件，等价于 $\operatorname{rev}(q)\times 10^{\operatorname{len}(p)}+\operatorname{rev}(p) \equiv b(\bmod\ 998,244,353)$。

使用 meet in the middle 的做法，需要使式子其中一边仅和 $p$ 有关，另一边仅和 $q$ 有关。

因此，原式可化为 $\operatorname{rev}(q)\equiv\dfrac{b-\operatorname{rev}(p)}{10^{\operatorname{len}(p)}}(\bmod\ 998,244,353)$。

代码实现：先枚举 $x$ 将所有的 $\dfrac{b-\operatorname{rev}(p)}{10^{\operatorname{len}(p)}}$ 存入哈希表中，再枚举 $y$ 确定合法的 $p$ 和 $q$。

枚举 $x$ 和 $y$ 至 $10^5$ 即可通过本题。

注意点：需要跳过一些 $x$ 和 $y$，使得开头和末尾不会为 $0$。

数字串长度最大为 $28$，应该算比较不错的。

```cpp
#include<bits/stdc++.h>
#define int long long
#define mod 998244353
#define B 100000
#define a first
#define b second
using namespace std;
int qpow(int mt,int p){
    int ret=1;
	for(;p;p>>=1,mt=mt*mt%mod)if(p&1)ret=ret*mt%mod;
	return ret;
}
pair<int,int>op[B];
unordered_map<int,int>trans;
string inttostring(long long x){
	stringstream ss;string s;
	ss<<x;ss>>s;
	return s;
}
int rev(int x){
	string s=inttostring(x);
	reverse(s.begin(),s.end());
	stringstream ss;
	ss<<s;ss>>x;
	return x;
}
string solve(int a,int b){
	trans.clear();
	for(int i=1;i<B;i++)if(i%10)trans[(b+mod-op[i].b)*qpow(op[i].a,mod-2)%mod]=i;
	for(int i=0;i<B;i++){
		if((a+i*mod)%10==0)continue;
		int val=rev(a+i*mod)%mod;
		if(trans.find(val)!=trans.end())
			return inttostring(trans[val]*mod)+inttostring(a+i*mod); 
	}
	return "";
}
signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	for(int k=1;k<B;k++){
		if(k%10==0)continue;
		string s=inttostring(rev(k*mod));
		op[k].a=1;
		for(auto i:s){
			op[k].a=op[k].a*10%mod;
			op[k].b=(op[k].b*10+(i-'0'))%mod;
		}
	}
	int t,id;cin>>t>>id;
	while(t--){
		int a,b;cin>>a>>b;
		cout<<solve(a,b)<<endl;
	}
	return 0;
}

```
