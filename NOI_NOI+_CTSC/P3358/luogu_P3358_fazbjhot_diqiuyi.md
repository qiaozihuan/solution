怎么题解区都是 flow，没有人写 dp 吗？

设 $f_{i,j,k}$ 表示当前位置还没有到达右端点的 $3$ 个区间分别为 $i,j,k$ 时答案的最大值。那么我们扫到一个区间的左端点时，就把用没它的状态更新有它的状态，到右端点就用有它的状态更新没它的状态，转移是不难的。

每个端点处只会涉及到 $O(n^{k-1})$ 个状态，所以复杂度是 $O(n^k)$ 的。由于空间限制比较小，需要进行卡常，令 $i\le j \le k$ 就可以有 $\dfrac{1}{6}$ 的空间常数，可以通过。
```cpp
#include <bits/stdc++.h>
#define ll long long	 
using namespace std;
int n,k,tot,len[505],id[505];
vector<pair<int,int> > v[100005];
vector<int> f[505][505];//这里的存的其实是 i,j-i,k-j
int main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>k;
	for(int i=1,l,r;i<=n;i++) cin>>l>>r,len[i]=r-l,v[l].push_back({1,i}),v[r].push_back({-1,i});
	for(int i=0;i<=n;i++)
		for(int j=(!i?0:1);j<n-i;j++)
			f[i][j].resize(n-i-j+2);
	for(int i=1;i<=100000;i++){
		sort(v[i].begin(),v[i].end());
		for(auto x:v[i])
			if(x.first==1){
				id[x.second]=++tot;
				f[0][0][tot]=f[0][0][0]+len[x.second];
				if(k>1)
					for(int i=1;i<tot;i++)
						f[0][i][tot-i]=f[0][0][i]+len[x.second];
				if(k>2)
					for(int i=1;i+1<tot;i++)
						for(int j=1;i+j<tot;j++)
							f[i][j][tot-i-j]=f[0][i][j]+len[x.second];
			}
			else{
				int I=id[x.second];
				f[0][0][0]=max(f[0][0][0],f[0][0][I]);
				if(k>1)
					for(int i=1;i<=tot;i++)
						if(i^I)
							f[0][0][i]=max(f[0][0][i],I>i?f[0][i][I-i]:f[0][I][i-I]);
				if(k>2)
					for(int i=1;i<tot;i++)
						if(i!=I)
							for(int j=1;i+j<=tot;j++)
								if(i+j!=I)
									f[0][i][j]=max(f[0][i][j],(I<i?f[I][i-I][j]:I<i+j?f[i][I-i][j+i-I]:f[i][j][I-i-j]));
			}
	}
	int ans=0;
	for(int i=0;i<=n;i++)
		for(int j=(!i?0:1);j<n-i;j++)
			for(int k=(!j?0:1);i+j+k<=n;k++)
				ans=max(ans,f[i][j][k]);
	cout<<ans<<'\n';
	return 0;
}
```
