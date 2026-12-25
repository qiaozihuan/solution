简单地，不知道为什么有紫。

先把无解判掉，就是 $2|k$ 或 $k=n$。前一个就是 $\text{popcount}(x)$ 不会改变奇偶性，显然不行。后者就是只能在 $0$ 和 $2^n-1$ 之间来回跳跃。注意特判 $k=n=1$，此时其实是有解的，不判会在 arc 那个题被卡掉一个点。

接下来，不妨猜测都有解，考虑如何构造。

若 $k=1$，其实就是格雷码，直接模拟即可。

发现异或的 $\text{popcount}$ 等于 $k$ 不是很好办，于是，我们把后 $k+1$ 位和前 $n-k-1$ 位掰开。只要我们构造出了 $n=k+1$ 的情况，剩下的构造其实是简单的。

然后发现 $n=k+1$ 其实很弱智，就是格雷码，然后每隔一个就异或上 $2^n-1$ 就行了。

然后就是整体的构造了。不妨取令 $n-k-1$ 位也是按格雷码顺序排列，发现拼接处会有问题，高位会有 $1$ 位的贡献。所以相邻两端的后 $k+1$ 位，应该有恰好 $k-1$ 个位置不同。这个可以通过把后面那一个段整体异或上一个数做到。

然后我们就轻松做到了 $O(2^n)$ 构造出答案，完全不需要用到线性基。其实这玩意对环也是成立的，但我不会证首尾异或和的 $\text{popcount}$ 也是 $k$。

代码：
```cpp
#include<bits/stdc++.h>
//#define int long long
using namespace std;
#define popc(x) __builtin_popcount(x)
int n,k;
vector<int>gray(int n){
	if(!n)return{0};
	if(n==1)return{0,1};
	vector<int>p=gray(n-1);
	vector<int>s;
	for(int i:p)s.push_back(i);
	reverse(p.begin(),p.end());
	for(int i:p)s.push_back(i|(1<<(n-1)));
	return s;
}
signed main(){
//	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>k;
	if(n==1&&k==1)return cout<<"1\n0 1",0;
	if(k>=n||!(k&1))return cout<<"0",0;
	cout<<"1\n";
	vector<int>low=gray(k+1),high=gray(n-k-1);
	int S=(1<<(k+1))-1;
	for(int i=1,l=low.size();i<l;i+=2)low[i]^=S;
	int X=0,lst=0;
	for(auto i:high){
		if(i)X=lst^((1<<(k-1))-1)^low[0];
		for(auto j:low)cout<<(((i<<(k+1))|j)^X)<<' ';
		lst=low.back()^X;
	}
	return 0;
}
```
