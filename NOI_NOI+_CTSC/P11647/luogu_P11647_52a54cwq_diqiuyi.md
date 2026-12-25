由于数据是随的，可以认为两个不恒等的式子结果不同。

注意到如果知道 $a_0,a_1$ 的值，那么问 $(0,2),(0,3)\cdots$ 和 $(1,2),(2,3)\cdots$ 可以直接确定出整个序列。所以考虑一次问链，一次问菊花的结构。

首先这个结构不能是对称的，不然无法区分。考虑询问 $(0,2),(0,3)\cdots$ 和 $(0,1),(1,2)\cdots$。

注意到 $w(i,i+1)-w(i+1,i+2)=w(i,i+3)-w(i+2,i+3)$，而当且仅当 $i=0$ 时左边的两个东西都是在第二次询问中。

所以在第一次询问中枚举 $x$，第二次询问中枚举 $y$，然后把 $(x,y)$ 扔进 $x-y$ 的桶中。然后再在第二次询问中枚举 $u,v$，并假设 $a_0+a_1=u,a_1+a_2=v$，这要求 $u-v$ 的桶大小恰好为 $1$。不难发现能满足这个条件的 $(u,v)$ 只有 $(a_0+a_1,a_1+a_2)$ 和 $(a_0+a_1,a_2+a_3)$。那直接在第一次询问中枚举 $a_1+a_2$ 即可解出 $a_0,a_1,a_2$，然后只用做 $O(n)$ 次 check。

check 可以考虑之前处理的那个桶，设 $a_0+a_i=u,a_i+a_{i+2}=v$，那 $u-v$ 的桶大小应当为 $2$，记里面除 $(u,v)$ 外的二元组为 $(x,y)$，则 $a_0+a_{i+2}=x,a_{i+1}+a_{i+2}=y$，可以由此解出 $a_{i+2}$，那么可以做到 $O(n)$ 或者 $O(n\log n)$ check。

这样就做完了，复杂度为 $O(n^2)$ 或 $O(n^2\log n)$。
```cpp
#include<bits/stdc++.h>
#include<vector>
std::vector<long long> game(int n);
std::vector<long long> ask(std::vector<int> x,std::vector<int> y);
#define ll long long
using namespace std;
const ll inf=1e18;
vector<ll> game(int n){
	vector<int> x,y;
	for(int i=1;i<n-1;i++) x.push_back(0),y.push_back(i+1);
	auto r1=ask(x,y);
	x.clear(),y.clear();
	for(int i=0;i<n-1;i++) x.push_back(i),y.push_back(i+1);
	auto r2=ask(x,y);
	unordered_map<ll,vector<pair<ll,ll>>> tag;
	for(ll i:r1)
		for(ll j:r2)
			tag[i-j].push_back({i,j});
	vector<ll> a(n);
	for(ll i:r2)
		for(ll j:r2)
			if(tag.count(i-j)&&tag[i-j].size()==1){
//				cerr<<i<<' '<<j<<' '<<n<<endl;
				for(ll k:r1){
					if(k+i+j&1) continue;
//					cerr<<k<<endl;
					a[0]=(k+i-j)/2,a[1]=(-k+i+j)/2,a[2]=(k-i+j)/2;
					ll X=tag[i-j][0].first,Y=tag[i-j][0].second;
					a[3]=(Y+X-k)/2;
					ll u=k,v=X,w=Y;
					bool flg=1;
					for(int o=4;o<n;o++){
//						cerr<<o<<endl;
						if(tag[u-w].size()!=2){
							flg=0;
							break;
						}
						auto rs=tag[u-w][tag[u-w][0]==make_pair(u,w)];
						ll x=rs.first,y=rs.second;
						a[o]=(x+y-v)/2,u=v,w=y,v=x;
					}
//					cerr<<flg<<endl;
					if(flg) return a;
				}
			}
	assert(0);
	return a;
}
```
