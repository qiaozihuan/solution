省集考前几天刚出来的题，何意味。

首先 $n$ 是偶数是简单的，如果一个颜色出现奇数次，则要求这个颜色出现的位置编号总和是个小数，显然无解。否则所有颜色都出现偶数次，对称着摆就行了。

考虑 $n$ 是奇数的情况。容易发现中间的位置只能用一次，因此如果有两个颜色都只出现一次，那这两种颜色都要占中间的位置，就无解。

考虑弱化问题。如果 $n$ 是奇数，所有颜色都出现 $3$ 次，只有一种颜色出现 $1$ 次，怎么构造？

首先出现 $1$ 次的颜色肯定要放中间的位置，剩下 $\frac{n-1}{3}$ 种出现 $3$ 次的颜色需要占除了中间位置外剩下的 $n-1$ 个位置。

模拟赛的时候手玩了一下，发现了一组构造：记 $k=\frac{n-1}{3}$（显然因为 $n$ 是奇数，所以 $k$ 是偶数），对于前 $\frac{k}{2}$ 种颜色，第 $i$ 种颜色放在 $i$、$\frac{n+1}{2}+i$，$n-2i+1$ 三个位置，平均值为 $\frac{n+1}{2}$；对于第 $\frac{k}{2}+1$ 到第 $n$ 种颜色，第 $i$ 种颜色放在 $i$、$i+\frac{k}{2}$、$n-2i+k$ 三个位置，平均值也为 $\frac{n+1}{2}$（因为 $k=\frac{n-1}{3}$，可以算一下）。这样放正好能做到不重不漏。这样讲可能有点难理解，举个例子就知道了：当 $n=13$，$k=4$ 时，构造是 $[1,2,3,4,3,4,5,1,2,2,4,1,3]$（数字表示颜色种类，$5$ 表示只出现一次的颜色）。

然后对于一般情况怎么做呢？还是通过对称着摆的方式把所有出现偶数次的颜色消掉，出现奇数次的颜色消到剩 $3$ 次，这样就归到上面那个问题了（因为至多 $1$ 种只出现 $1$ 次的颜色）。然后考虑如果没有只出现 $1$ 次的颜色，就选一种出现 $3$ 次的颜色把一个放到中间位置，然后这个颜色就只剩 $2$ 次了，可以对称着消掉了。

如果还是比较难理解可以看代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[500005],b[500005];
vector<int>p3;
int main(){
	ios::sync_with_stdio(0);cin.tie(0);
	int T;
	cin>>T;
	while(T--){
		int n,m;
		cin>>n>>m;
		p3.clear();
		for(int i=1;i<=m;i++)a[i]=0;
		for(int i=1;i<=n;i++){
			int c;
			cin>>c;
			a[c]++;
		}
		if(n%2==0){
			bool flag=0;
			for(int i=1;i<=m;i++)if(a[i]%2==1)flag=1;
			if(flag){
				cout<<"NO\n";
				continue;
			}
			int pt=0;
			for(int i=1;i<=m;i++){
				while(a[i]){
					b[++pt]=i;
					b[n-pt+1]=i;
					a[i]-=2;
				}
			}
			cout<<"YES\n";
			for(int i=1;i<=n;i++)cout<<b[i]<<' ';
			cout<<'\n';
			continue;
		}
		int cnt1=0,pos1=0;
		for(int i=1;i<=m;i++)if(a[i]==1)cnt1++,pos1=i;
		if(cnt1>1){
			cout<<"NO\n";
			continue;
		}
		int pt=0;
		for(int i=1;i<=m;i++){
			while(a[i]&&a[i]!=1&&a[i]!=3){
				b[++pt]=i;
				b[n-pt+1]=i;
				a[i]-=2;
			}
			if(a[i]==3)p3.push_back(i);
		}
		if(!cnt1){
			int w=p3.back();
			b[n/2+1]=w;
			b[++pt]=w;
			b[n-pt+1]=w;
			p3.pop_back();
		}else b[n/2+1]=pos1;
		assert(p3.size()%2==0);
		pt++;
		for(int i=0;i<p3.size()/2;i++){
			b[pt+i]=p3[i];
			b[n/2+i+2]=p3[i];
			b[n-pt-i*2]=p3[i];
		}
		for(int i=p3.size()/2;i<p3.size();i++){
			b[pt+i]=p3[i];
			b[pt+i+p3.size()/2]=p3[i];
			b[n-pt-(i-p3.size()/2)*2+1]=p3[i];
		}
		cout<<"YES\n";
		for(int i=1;i<=n;i++)cout<<b[i]<<' ';
		cout<<'\n';
	}
}
```
