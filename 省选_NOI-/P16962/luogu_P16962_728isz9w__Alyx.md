可以先把所有数除以 $\gcd(a_1, a_2, \dots, a_n)$。  
题目中要求前缀 $\gcd$ 与后缀 $\gcd$ 不相等，考虑怎么判断。

发现如果可以把 $a$ 重排为这个形式：
$$px_1,\, px_2,\, \dots,\, (r),\, qx_k,\, qx_{k+1},\, \dots,\, qx_n$$
其中 $p, q$ 是两个不相等的质数，$r$ 可以有最多一个且不含因数 $p, q$。

此时这个序列一定满足条件，因此只需判断 $a$ 能否划分出两个 $\gcd$ 为 $p, q$ 的集合且剩下少于 1 个数。

具体地，先考虑 $a_1$。
它一定在其中一个集合中或者是 $s$，可以枚举 $a_1$ 的质因数并作为 $p$，划分出能被整除的，再判断不能整除的数里是否只有最多一个数不含相同因数。
如果不行，那 $a_1$ 就是 $s$，对 $a_2$ 进行同样的判断即可，注意此时不能整除的数里只能含相同因数。

时间复杂度最坏 $O(\sqrt{V} + \log V (\sqrt{V} + n\log V))$，跑不满，可以通过。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9') f=(ch=='-')?-1:1,ch=getchar();
	while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=getchar();
	return x*f;
}
inline void print(int x){
	if(x<0) putchar('-'),x=-x;
	if(x>9) print(x/10);
	putchar(x%10+'0');
} 
const int N=1e6+10;
int a[201010],n;
vector<int> f(int x){ // 分解质因数
	vector<int> res;
	if(x<2) return res;
	int cnt=0;
	while(x%2==0) cnt++,x/=2;
	if(cnt) res.push_back(2);
	for(int i=3;i*i<=x;i+=2){
		cnt=0;
		while(x%i==0) cnt++,x/=i;
		if(cnt) res.push_back(i);
	}
	if(x>1) res.push_back(x);
	return res;
}
bool chk1(vector<int> a1){ // 判断 a[1]
	for(auto p:a1){
		vector<int> w;
		for(int i=1;i<=n;i++) if(a[i]%p!=0) w.push_back(a[i]);
		if(w.size()<=1){puts("YES");return 1;}
		vector<int> w1=f(w[0]);
		for(auto q:w1){
			int cnt=0;
			for(auto wx:w) if(wx%q==0) cnt++;
			if(cnt>=w.size()-1){puts("YES");return 1;}
		}
		vector<int> w2=f(w[1]);
		for(auto q:w2){
			int cnt=0;
			for(auto wx:w) if(wx%q==0) cnt++;
			if(cnt==w.size()-1){puts("YES");return 1;}
		}
	}
	return 0;
}
bool chk2(vector<int> a2){ // 判断 a[2]
	for(auto p:a2){
		vector<int> w;
		for(int i=2;i<=n;i++) if(a[i]%p!=0) w.push_back(a[i]);
		if(w.size()<=1){puts("YES");return 1;}
		vector<int> w1=f(w[0]);
		for(auto q:w1){
			int cnt=0;
			for(auto wx:w) if(wx%q==0) cnt++;
			if(cnt==w.size()){puts("YES");return 1;}
		}
		vector<int> w2=f(w[1]);
		for(auto q:w2){
			int cnt=0;
			for(auto wx:w) if(wx%q==0) cnt++;
			if(cnt==w.size()){puts("YES");return 1;}
		}
	}
	return 0;
}
signed main(){
	int t=read();
	while(t--){
		n=read();
		int g=0;
		for(int i=1;i<=n;i++) a[i]=read(),g=__gcd(g,a[i]);
		for(int i=1;i<=n;i++) a[i]/=g;
		vector<int> a1=f(a[1]);
		bool c1=chk1(a1);
		if(c1) continue;
		vector<int> a2=f(a[2]);
		bool c2=chk2(a2);
		if(c2) continue;
		puts("NO");
	}
	return 0;
}
```
