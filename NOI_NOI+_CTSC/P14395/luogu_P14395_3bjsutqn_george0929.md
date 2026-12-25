笑喷了，随机化冲过去了。

随机一个位置 $x$，$x$ 每个都翻一遍，不难发现 $x$ 卡片上的值出现次数一定是奇数，这样能确定 $x$ 卡片的值，然后对 $\neq x$ 的询问 $(x,y)$，可以确定 $y$ 上的值。

这样每次期望确定一半卡片的值，对于未确定的卡片重复这样的过程。注意可能需要把 $x$ 也放入未确定卡片堆，来保证每个值仍然出现两次。

期望询问次数 $T(n)=n+T(\frac{n}{2})=2n$ 次，其中 $n=100$，因此期望只需要 $200$ 次，给了 $300$ 次卡卡就过了。

```cpp
#include<bits/stdc++.h>
using namespace std;
int Flip(int, int);
void Answer(int, int, int);
void Solve(int, int);
mt19937 rnd(20090929);
int n;
int t[105],cnt[105];
int col[105];
void work(vector<int> v){
	shuffle(v.begin(),v.end(),rnd);
	int sz=(int)v.size();
	if(sz==2){
		col[v[0]]=col[v[1]]=Flip(v[0],v[1]);
		return;
	}
	if(sz==0) return; 
	memset(cnt,0,sizeof(cnt));
	for(int i=1;i<sz;i++){
		t[i]=Flip(v[0],v[i]);
		cnt[t[i]]++;
	}
	int now=-1;
	for(int i=0;i<n;i++){
		if(cnt[i]&1){
			now=i;
			break;
		}
	}
	vector<int> nx;
	for(int i=1;i<sz;i++){
		if(t[i]!=now){
			col[v[i]]=t[i];
		}else nx.push_back(v[i]);
	}
	nx.push_back(v[0]);
	work(nx);
}
void Solve(int T, int _N){
	n=_N;
	vector<int> v;
	for(int i=0;i<2*n;i++) v.push_back(i);
	work(v);
	int I[55]={},J[55]={};
	for(int i=0;i<2*n;i++){
		if(!I[col[i]]) I[col[i]]=i;
		else J[col[i]]=i;
	}
	for(int i=0;i<n;i++) Answer(I[i],J[i],i);
	return;
}
```
