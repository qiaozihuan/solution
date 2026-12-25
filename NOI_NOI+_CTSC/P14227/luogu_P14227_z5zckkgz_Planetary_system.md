## 思路分析：
既然不要求询问是排列，最容易想到的是 $1$ 次确定 $2$ 个数。每次以一个 $mid$ 分开，左边全为 $x$，右边全为 $y$，根据询问不同确定 $x,y$ 的位置。

- 为 $2$，$x$ 在左边，$y$ 在右边。
- 为 $0$，$x$ 在右边，$y$ 在左边。
- 为 $1$，不确定在哪边，但 $x,y$ 在同一边。

采取分治写法，$s$ 表示确定在 $l\sim r$ 中的数。每次将区间二分，双指针遍历 $s$，分别扔到左边和右边询问，根据上述做法确定位置。

但是 $1$ 的情况怎么处理呢？我们开 $n$ 个缓存数组，存储与 $i$ 捆绑的数，只需要在确定时一起添加即可。那既然需要另一边的数确定位置，双指针只走一个捆绑起来即可。这里使用启发式合并。

还有一种情况是最后 `i++,j--` 到达了 $i=j$ 的状态，那么当前的 $i$ 及其捆绑的数直接扔进未满的那边即可。

一个技巧是将 $s$ 随机打乱，[这篇题解](https://www.luogu.com.cn/article/dy24o0za)简单说明了询问次数在 $6666$ 内。
## AC Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+10;
int n,ans[N];
vector<int>g[N];
int qry(int mid,int x,int y){
	cout<<"0 ";
	for(int i=1;i<=mid;i++)cout<<x<<' ';
	for(int i=n;i>mid;i--)cout<<y<<' ';
	cout<<'\n';cout.flush();
	int res;cin>>res;return res;
}
void solve(int l,int r,vector<int>s){
	if(l>r)return;
	if(l==r){ans[l]=s[0];return;}
	for(int i:s)g[i].clear(),g[i].push_back(i);
	int mid=l+r>>1;
	random_shuffle(s.begin(),s.end());
	vector<int>ls,rs;
	int i=0,j=s.size()-1;
	for(;i<j;){
		int x=s[i],y=s[j],k=qry(mid,x,y);
		if(k==2){
			for(int p:g[x])ls.push_back(p);
			for(int p:g[y])rs.push_back(p);
			i++,j--;
		}else if(k==0){
			for(int p:g[y])ls.push_back(p);
			for(int p:g[x])rs.push_back(p);
			i++,j--;
		}else if(g[x].size()<g[y].size()){
			for(int p:g[x])g[y].push_back(p);
			i++;
		}else{
			for(int p:g[y])g[x].push_back(p);
			j--;
		}
	}
	if(i==j)for(auto p:g[s[i]])
		if(ls.size()!=mid-l+1)ls.push_back(p);
		else 				  rs.push_back(p);
	solve(l,mid,ls);
	solve(mid+1,r,rs);
}
signed main(){
    cin>>n;
    vector<int>s;
	for(int i=1;i<=n;i++)
		s.push_back(i);
    solve(1,n,s);
    cout<<"1 ";
    for(int i=1;i<=n;i++)
		cout<<ans[i]<<' ';
	cout.flush();
	return 0;
}

```
完结撒花！！！
