考虑对计算权值进行转换。

我们直接计算具体的值十分困难，但是我们知道计算最终值是若干 $p_i$ 相加组成，我们将 $k$ 表示为 $\sum r_ip_i$ 的形式，我们需要考虑怎样的 $r$ 能够构造，在此基础上尽量容易构造。

首先我们考虑最大化 $\sum r_ip_i$。

首先 $r_n=0$，因为一个数不可能两边都是 $n$。

我们考虑从大到小插入数到序列，每次插入后增加两边中的最小值。

我们尽量让大的数次数更多，我们考虑插入最大两个数时二者被计算都是 $0$ 次，并且我们发现 $n-1$ 至多之后被统计一次，必须插到它和 $n$ 之间。然后是 $n-2$ 插在中间的话之后至多统计两次，因为两边各可以贡献一次。之后每个数至多统计两次，直到 $2$，至多一次，然后 $1$ 是零次，$\sum r_i$ 每个次数都是一个数带来的，于是也有上限要求，只有 $n-2$ 个数能贡献次数。

我们考虑最大构造就是从大到小每个数次数都吃满，计算这个就是考虑谁被谁吃，最后一个吃的是 $1$。

我们先考虑 $k$ 是否超过这个数，超过了就报告无解。

否则当 $k=1$ 时容易看出难以构造，也无解。

然后考虑将 $k$ 表示为这些数相加，从大到小贪心，如果最后需要使用 $1$，就调整一下，如果 $2$ 使用两次说明 $n$ 比较小，考虑 $n\le6$ 时比较复杂，直接爆搜，否则贪心选取，如果选到 $1$ 就改成 $2$，然后上一个选的选小一点，这样就有一个很长的前缀每个选满，以及至多两个数选一次。

考虑第一部分，考虑是从 $n-1$ 到 $g+1$，考虑构造序列 $n,g+1,g+2\dots n-2,n-1$，这时候都被统计了一次，然后相邻两个数再插入小的即可让每个人被统计满。

之后从 $g$ 到 $1$ 考虑，每次如果这个数还没插入就插入到最后面，如果要被统计一次就插入还剩的最大数插入到当前数前面即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define endl "\n"
int n,k;
int a[2000009];
bool vis[2000009];
vector<int> s[9][39];
void dfs(int t){
	if(t==n+1){
		int x;
		x=0;
		for(int i=1;i<=n;i++){
			int l,r;
			l=r=0;
			for(int j=i-1;j>=1;j--)if(a[j]>a[i]){
				l=a[j];
				break;	
			}
			for(int j=i+1;j<=n;j++){
				if(a[j]>a[i]){
					r=a[j];
					break;
				}
			}
			x+=min(l,r);
		}
		if(!s[n][x].size()){
			for(int i=1;i<=n;i++){
				s[n][x].push_back(a[i]);
			}
		}
		return;
	}
	for(int i=1;i<=n;i++){
		if(!vis[i]){
			vis[i]=1;
			a[t]=i;
			dfs(t+1);
			vis[i]=0;
		}
	}
}
int z[2000009];
 
void _main(){
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		z[i]=0; 
	}
	if(n<=6){
		if(k<=36&&s[n][k].size()){
			for(int j=0;j<s[n][k].size();j++){
				cout<<s[n][k][j]<<" ";
			}
			cout<<endl;
			return;
		}else{
			cout<<-1<<endl;
		}
		return;
	}
	int sx;
	sx=n-1;
	int gg;
	gg=n-3;
	for(int i=n-2;i>=1;i--){
		if(gg==0)break;
		if(gg==1){
			sx+=i;
			gg=0;
			break;
		}
		if(gg>=2){
			sx+=i+i;
			gg-=2;
			continue;
		}
	}
	if(k>sx||k==1){
		cout<<-1<<endl;
		return;
	}
	for(int i=n-1;i>=1;i--){
		if(k<i){
			continue;
		}
		if(k==i+1){
			z[i-1]++,z[2]++;
			k=0;
			break;
		}
		z[i]++;
		k-=i;
		if(i==n-1||k<i){
			continue;
		}
		if(k==i+1){
			z[i-1]++,z[2]++;
			k=0;
			break;
		}
		z[i]++;
		k-=i;
	}
	gg=n-1;
	while(z[gg]==2-(gg==n-1)){
		gg--;
	}
	a[1]=n;int zz;
	zz=gg;
	int inn;
	inn=1;
	for(int i=2;i<=n-gg;i++){
		a[++inn]=(zz--);
		a[++inn]=i+gg-1;
	}
	int ggg;
	ggg=0;
	for(int i=gg;i>=1;i--){
		if(zz>=i){
			a[++inn]=(zz--);
		}
		if(z[i]){
			for(int j=1;j<=inn;j++){
				if(a[j]==i){
					for(int k=inn+1;k>j;k--){
						a[k]=a[k-1];
					}
					++inn;
					a[j]=(zz--);
					break;
				}
			}
		}
	}
	for(int i=1;i<=n;i++){
		cout<<a[i]<<" ";
	}
	cout<<endl;
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	for(int i=1;i<=6;i++){
		n=i;
		dfs(1);
	}
	int T,C;
	cin>>T>>C;
	while(T--){
		_main();
	}
	return 0;
}
```
