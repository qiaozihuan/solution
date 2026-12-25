## 题意
交互题，猜一个长度为 $n$ 的排列，给出一个值域在 $[1,n]$ 之间的序列，返回正确的数的个数，次数限制 $6666$，$n\le1000$。

## 思路
不难想到分治的算法，每次挑选这个区间可能的出现的两个数 $x,y$，分别放在 $1\sim mid$ 和 ${mid+1}\sim n$，若返回 $2$ 则说明两个数都对了，$0$ 则是放反了，
$1$ 则是不确定，那么先不动，和下一个数合并，直到碰到一个确定的数再将合并的数一起处理即可，最后还剩下的数判断哪边少放哪边即可，最后只要保证每次选数都是随机选数即可通过。

## 证明
参考了 [fkxr的题解](https://www.luogu.com.cn/article/dy24o0za)。

对于每次操作，$50\%$ 的概率减少 $2$ 个数，$50\%$ 的减少 $1$ 个数，期望减少 $\frac{3}{2}$ 个数，那么每个区间确定所有数的期望次数就是 $\frac{2}{3}(r-l+1)$，所以期望询问次数就是 $\frac{2}{3}n\log n$，在 $n=1000$ 的时候便约等于 $6666$ 次，只要保证随机取数就行。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+10;
int n,a[N];
int query(int pos,int x,int y){
	cout<<"0 ";
	for(int i=1;i<=pos;i++) cout<<x<<" ";
	for(int i=pos+1;i<=n;i++) cout<<y<<" ";
	cout<<endl;
	int cnt;
	cin>>cnt;
	return cnt;
}
void solve(int l,int r,vector <int> g){
	if(l==r) return a[l]=g[0],void();
	random_shuffle(g.begin(),g.end());
	int mid=l+r>>1,pos=0;
	vector <int> L,R;
	for(int i=0;i+1<g.size();i++){
		int x=query(mid,g[i],g[i+1]);
		if(x==0){
			for(;pos<=i;pos++) R.push_back(g[pos]);
			L.push_back(g[pos++]);
			i++;
		}
		if(x==2){
			for(;pos<=i;pos++) L.push_back(g[pos]);
			R.push_back(g[pos++]);
			i++;
		}
	}
	if(pos<g.size()){
		if(L.size()<mid-l+1) for(;pos<g.size();pos++) L.push_back(g[pos]);
		else for(;pos<g.size();pos++) R.push_back(g[pos]);
	}
	solve(l,mid,L);
	solve(mid+1,r,R);
}
signed main(){
	cin>>n;
	vector <int> g;
	for(int i=1;i<=n;i++) g.push_back(i);
	solve(1,n,g);
	cout<<"1 ";
	for(int i=1;i<=n;i++) cout<<a[i]<<" ";
	cout<<flush;
	return 0;
}

```
