感觉相当困难啊。

题面没说交互库不自适应，所以我们声称交互库自适应。

我们考虑根据数据范围得到我们需要在 $1.25n$ 次询问内得到答案。

考虑一张图 $n$ 个点，每个点代表排列一个数。两个点边权是是两个数差的绝对值。

我们一次可以询问一条长为 $3$ 的链边权之和。

我们考虑计算出所有数和 $a_1$ 差的绝对值。

也就考虑一个菊花，每次求两条边权和，求所有边权和。

我们发现每相邻两条边问一下即可列方程计算。

现在我们还有 $0.25n$ 次询问。

考虑按照和 $a_1$ 差的绝对值分类。

考虑一个数是黑的当且仅当比 $a_1$ 大，否则就是白的。特别的，$a_1$ 是灰色。

我们把所有数颜色取反，也就是把 $a_i$ 变为 $n+1-a_i$ 显然仍然符合题意，我们只关心两个点是否是同一颜色。

显然对于差绝对值大于某个值的类，它们都只有一个数，我们钦定这些数是黑的。

剩下最多只有 $\frac{n}{2}$ 类，我们知道一类中两个数颜色必然不同，于是只关心每一类第一个数之间的颜色关心。

我们一次询问只能涉及三个类两对关系，因此考虑能否做到。

考虑计算相邻两类颜色的异或和（黑色是一，白色是零），这样可以计算所有类的颜色。

考虑询问三个相邻的类，绝对值分别为 $m,m-1,m-2$。

根据相邻两项的颜色异或和不同，可能有四种情况。

全是同一个颜色，此时应当返回 $2$。

$m-1$ 颜色不同，此时应当返回 $4m-4$。

$m$ 颜色不同，此时应当返回 $2m$。

$m-2$ 颜色不同，此时应当返回 $2m-2$。

我们发现当 $m\ge3$ 的时候四个数互不相同。

而当 $m=2$ 的时候我们直接计算手头一对数异或和即可，容易计算。

于是即可在 $1.25n$ 次询问内做完。

```cpp
#include<bits/stdc++.h>
using namespace std;
int query(int i, int j, int k);
int a[1000009];
vector<int> s[1000009];
bool w[1000009];
vector<int> solve(int n, int sid){
	for(int i=1;i<=n;i++){
		a[i]=0;
		s[i].clear();
		w[i]=0;
	}
	for(int i=2;i<n;i++){
		a[i]=query(i,1,i+1);
	}
	a[n]=query(n,1,2);
	int sum;
	sum=0;
	for(int i=3;i<=n+1;i++){
		sum=a[i-1]-sum;
	}
	sum/=2;
	a[1]=sum;
	for(int i=2;i<=n;i++){
		a[i]=a[i]-a[i-1];
	}
	for(int i=n;i>1;i--){
		a[i]=a[i-1];
	}
	a[1]=0;
	for(int i=2;i<=n;i++){
		s[a[i]].push_back(i);
	}
	int m;
	m=n;
	while(s[m].size()<=1&&m){
		if(s[m].size()){
			a[s[m][0]]=m;
		}
		m--;
	}
	if(m==0){
		vector<int> ans;
		ans.clear();
		for(int i=1;i<=n;i++){
			ans.push_back(a[i]+1);
		}
		return ans;
	}
	if(s[m+1].size()){
		++m;
	}
	int M;
	M=m;
	while(m>=3){
		int x;
		x=query(s[m][0],s[m-1][0],s[m-2][0]);
		if(x==2){
			w[m]=w[m-1]=0;
		}else if(x==4*m-4){
			w[m]=w[m-1]=1;
		}else if(x==2*m){
			w[m]=1,w[m-1]=0;
		}else if(x==2*m-2){
			w[m]=0,w[m-1]=1;
		}
		m-=2;
	}
	if(m==2){
		int x;
		x=query(1,s[1][0],s[2][0])-1;
		if(x==1){
			w[2]=0;
		}else{
			w[2]=1;
		}
	}
	m=M;
	for(int i=1;i<m;i++){
		w[i]=w[i+1];
	}
	w[m]=0;
	for(int i=m-1;i>=0;i--){
		w[i]^=w[i+1];
	}
	for(int i=1;i<=m;i++){
		if(!w[i]){
			a[s[i][0]]=i;
			if(s[i].size()>1){
				a[s[i][1]]=-i;
			}
		}else{
			a[s[i][0]]=-i;
			if(s[i].size()>1){
				a[s[i][1]]=i;
			}
		}
	}
	sum=0;
	for(int i=1;i<=n;i++){
		sum=min(sum,a[i]);
	}
	vector<int> ans;
	ans.clear();
	for(int i=1;i<=n;i++){
		a[i]-=sum;
		a[i]++;
		ans.push_back(a[i]);
	}
	return ans;
}
```
