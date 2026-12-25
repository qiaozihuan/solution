### 思路
不难发现，如果已经计算过一组数的异或和，则仅更改其中一个元素后计算其异或和是 $O(1)$ 的。因此可以采用**随机化算法**，预处理前 $m$ 个数的异或和，再重复随机交换其中的数与剩下的数，直到找到答案或判断无解。   
注意特判 $m=n$ 时，若预处理算出的异或和不满足条件，可直接判断无解，否则在选取要交换的两个数时会无法选择。  

### 代码  

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5,Lim=1e7;
int T,n,m,a[N],p,cnt;
int Pows(int base,int t)
{
	if(t==0) return 1;
	if(t==1) return base;
	int x=Pows(base,t/2),ans=x*x;
	if(t&1) ans*=base;
	return ans;
}
void Output()
{
	for(int i=1;i<=m;i++) cout<<a[i]<<" ";
	cout<<"\n";
}
void Solve()
{
	cin>>n>>m;
	p=0,cnt=Pows(2,(int)log2(n)+1)-1;
	for(int i=1;i<=n;i++) a[i]=i;
	for(int i=1;i<=m;i++) p^=i;
	for(int times=1;times<=Lim/(T+1);times++)
	{
		if(p==cnt) {Output();return;}
		if(n==m) {cout<<"-1\n";return;}
		int p1=rand()%m+1,p2=rand()%(n-m)+m+1;
		p^=a[p1],p^=a[p2];
		swap(a[p1],a[p2]);
	}
	cout<<"-1\n";
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	srand(time(0));
	cin>>T;
	while(T--) Solve();
	return 0;
}
```
