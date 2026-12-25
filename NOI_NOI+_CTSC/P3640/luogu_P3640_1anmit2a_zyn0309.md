[题目传送门](https://www.luogu.com.cn/problem/P3640)

# 思路
## Task 1/3
卡复杂度为 $O(V^3)$ 的 Floyd，让 $V=101$ 即可。
### Code
```cpp
#include<bits/stdc++.h>
using namespace std;
signed main(){
	freopen("1.txt","w",stdout);
	int n=101;
	cout<<n<<"\n";
	for(int i=1;i<=n;++i)cout<<"0\n";
	cout<<"1\n0 1\n";
	return 0;
}
```
## Task 2
卡 BellmanFord，容易发现该算法每次向后一层就会把所有点和边遍历一遍，向后的层数为最短路经过的边数，那么让最短路经过的边尽量多即可。先连一条从 $0$ 到 $V-1$，边权全部为 $1$ 的链，剩下的次数全部拿来乱连一些边权较大的边就行了。为了放 Floyd 过去所以 $V=100$。
### Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii  pair<int,int> 
#define mk make_pair
#define pb push_back
signed main(){
	freopen("2.txt","w",stdout);
	int tot=(2222-22-294-5)/2;
	int n=100;
	cout<<n<<"\n";
	cout<<"0\n";
	for(int i=1;i<n;++i){
//	  cout<<"1 ";
//	  cout<<i-1<<" 1\n";
	  vector<pii>v;
	  v.pb(mk(i-1,1));
	  for(int j=0;j<n&&tot;++j){
		if(j==i-1||j==i)continue;
		v.pb(mk(j,666));
		--tot;
	  }
	  cout<<v.size()<<"\n";
	  for(pii p:v)cout<<p.first<<" "<<p.second<<" ";
	  cout<<"\n";
	}
	cout<<"10\n";
	for(int i=1;i<=10;++i)cout<<n-1<<" 0"<<"\n";
	return 0;
}
```
## Task 5
同样是卡 BellmanFord 但是能连的边变少了，因为不用放 Floyd 所以可以把 $V$ 取大一点，手动枚举一下 $V$ 取多少时能过。
### Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii  pair<int,int> 
#define mk make_pair
#define pb push_back
signed main(){
	freopen("5.txt","w",stdout);
	int n=285;
	int tot=(1016-n-2*(n-1)-22)/2;
	cout<<n<<"\n";
	cout<<"0\n";
	for(int i=1;i<n;++i){
//	  cout<<"1 ";
//	  cout<<i-1<<" 1\n";
	  vector<pii>v;
	  v.pb(mk(i-1,1));
	  for(int j=0;j<n&&tot;++j){
		if(j==i-1||j==i)continue;
		v.pb(mk(j,99999));
		--tot;
	  }
	  cout<<v.size()<<"\n";
	  for(pii p:v)cout<<p.first<<" "<<p.second<<" ";
	  cout<<"\n";
	}
	cout<<"10\n";
	for(int i=1;i<=10;++i)cout<<n-1<<" 0"<<"\n";
	return 0;
}
```
## Task 4/6
个人认为最难的一个，也是我卡的最久的。

卡 Dijkstra，直接用负边构造一个不满足三角形不等式的就行了，如下图。
![](https://cdn.luogu.com.cn/upload/image_hosting/tlj0ct9u.png)
你试一下会发现直接把这玩意复制很多个运行次数是不会倍增的，因为你不能保证前面更新一点后面全都会更新一遍，所以要让上图中 $1$ 到 $2$ 那条边的值从后往前每次 $\times 2$，这样每复制一个答案就会翻倍了。
### Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii  pair<int,int> 
#define mk make_pair
#define pb push_back
vector<pii>v[505];
signed main(){
	freopen("4.txt","w",stdout);
	int tot=0,n=33;
	cout<<n<<"\n";
	++tot;
	for(int i=1;i<n;i+=2){
	  v[i].pb(mk(i+1,-1));
	  v[i].pb(mk(i+2,-2));
	}
	for(int i=2;i<n;i+=2)v[i].pb(mk(i+1,-2*pow(2,(n-i)/2)));
	for(int i=1;i<=n;++i){
	  cout<<v[i].size()<<" ";
	  tot+=2*v[i].size()+1;
	  for(pii p:v[i])cout<<p.first-1<<" "<<p.second<<" ";//<<(int)(1.0*p.second/mi*-1e6)<<" ";
	  cout<<"\n";
//	  for(pii p:v[i])cout<<i<<" "<<p.first<<" "<<p.second<<"\n";
	}
	int qwq=6;
	cout<<qwq<<"\n";
	++tot;
	for(int i=1;i<=qwq;++i)cout<<"0 "<<n-1<<"\n",tot+=2; 
	cerr<<tot<<"\n";
	return 0;
}
```
## Task 7
没见过的算法，但是看一眼发现这个东西外层在枚举答案，根据限制边数一定是 $1501$ 条，而且 $70<V<1000$，因此我们可以让答案比较大，也就是让图比较稠密，直接随机生成一个 $V=71$ 的无自环和重边的随机图就好了。
### Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii  pair<int,int> 
#define mk make_pair
#define pb push_back
mt19937 rnd(time(0));
vector<pii>v;
signed main(){
	freopen("7.txt","w",stdout);
	int n=71,E=1501;
	cout<<n<<" "<<E<<"\n";
	for(int i=0;i<n;++i)
	for(int j=i+1;j<n;++j)
	  v.pb(mk(i,j));
	random_shuffle(v.begin(),v.end());
	for(int i=0;i<E;++i)cout<<v[i].first<<" "<<v[i].second<<"\n";
	return 0;
}
```
## Task 8
同上一问，发现它在枚举答案，为了让它跑过去就让答案小一点。如果输出一个二分图，那么答案显然为 $2$。同时为了让它跑过去把 $V$ 也调小一点，但是不能太小否则二分图最大边数不够。输出二分图的方法就是固定编号为奇数的点在二分图的一边，编号为偶数的点在另一边。然后随机 $1501$ 条就行了。
### Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii  pair<int,int> 
#define mk make_pair
#define pb push_back
mt19937 rnd(time(0));
vector<pii>v;
signed main(){
	freopen("8.txt","w",stdout);
	int n=150,E=1501;
	cout<<n<<" "<<E<<"\n";
	for(int i=0;i<n;++i)
	for(int j=i+1;j<n;++j){
	  if((i&1)==(j&1))continue;
	  v.pb(mk(i,j));
	}
	random_shuffle(v.begin(),v.end());
	for(int i=0;i<E;++i)cout<<v[i].first<<" "<<v[i].second<<"\n";
	return 0;
}
```
