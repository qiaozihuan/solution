## [猴子大战](https://www.luogu.com.cn/problem/P4507)

我的第一篇题解🎉🎉🎉

看到题目不难想到暴力 $f_{S}$ 表示当前小 Q 拥有 $S$ 中的猴子牌。列出方程后高斯消元即可，会发现时间复杂度是 $O\left((2^n)^3\right)$，无法接受，我们需要考虑如何优化。

我们令 $E_i$ 表示小 Q 拥有 $i$ 这张猴子牌并且最终获胜的概率。会发现 $\forall i,j\in U,i\ne j$，$E_i$ 和 $E_j$ 是两个互斥事件。则 $f$ 具有可加性，即 $f_{i\cup j}=f_i+f_j$。

我们可以列出式子：

$$
f_i=\sum\limits_{j\in U \land j\ne i}\frac{P_{i,j}\times f_{i\cup j}}{n-1}
$$

根据 $f_{i\cup j}=f_i+f_j$ 可以化简得到

$$
0=\left(\left(\sum\limits_{j\in U \land j\ne i}{P_{i,j}}\right)+1-n\right)\times f_i+\sum\limits_{j\in U \land j\ne i}P_{i,j}\times f_j
$$

我们又知道 $\sum f_i = 1$，所以列出方程再高斯消元即可。时间复杂度 $O(n^3)$


最后附上代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
struct Mat
{
	int n;
	vector<vector<double> > a;
	Mat(int _n):n(_n),a(_n,vector<double>(_n)){}
	vector<double> &operator [](int now){return a[now];}
	void gauss(vector<double>& b)
	{
		Mat now=*this;
		for(int i=0;i<n;++i)
		{
			for(int j=i+1;j<n;++j)
				if(abs(now[j][i])>abs(now[i][i]))
					swap(now[j],now[i]),swap(b[j],b[i]);
			for(int j=i+1;j<n;++j)now[i][j]=now[i][j]/now[i][i];
			b[i]=b[i]/now[i][i];
			for(int j=0;j<n;++j)
			{
				if(j==i)continue;
				for(int k=i+1;k<n;++k)
					now[j][k]=now[j][k]-now[j][i]*now[i][k];
				b[j]=b[j]-now[j][i]*b[i];
			}
		}
		return;
	}
};
int n,m;
double ans;
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	Mat A(n);
	vector<double> b(n);
	for(int i=0;i<n;++i)
	{
		A[i][i]=1-n;
		for(int j=0;j<n;++j)
		{
			double P;
			cin>>P;
			if(i!=j)A[i][i]+=P,A[i][j]+=P;
		}
	}
	for(int i=0;i<n;++i)A[n-1][i]=1;b[n-1]=1;
	A.gauss(b);
	while(m--)
	{
		ans=0;
		string _01;
		cin>>_01;
		for(int i=0;i<n;++i)ans+=b[i]*(_01[i]-'0');
		cout<<fixed<<setprecision(8)<<ans<<"\n";
	}
	return 0;
}
```
