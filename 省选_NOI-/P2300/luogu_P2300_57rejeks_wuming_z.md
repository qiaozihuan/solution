~~调了一天的做法。~~ ~~建议配合图片食用。~~
![](https://cdn.luogu.com.cn/upload/image_hosting/oqv3t4og.webp)


首先正常人应该都是想到这么一个 $dp$ 状态：  
考虑 $dp_{i,j}$ 表示前 $i$ 个中合并 $j$ 次后最后一段的最小值。

接下来考虑建一个以 $i$ 为 $x$ 轴，$j$ 为 $y$ 轴的坐标系，每个 $dp_{i,j}$ 的前驱转移节点构成一个以 $(i-1,j)$ 为终点的斜率为 $1$ 的直线 $f_1(i,j)$（绿对紫，红对灰）。

手模+证明发现 $y_1<y_2$ 时 $dp_{x,y_1}<dp_{x,y_2}$（分析 $f_1(x,y_1)$ 与 $f_1(x,y_2)$ 得证）。

分析每个 $i$ 和与之对应的最小 $j=f_2(i)$ 形成的图像 $\{f_2(1),f_2(2),...\}$，发现 $f_2(i)$ 单调不降且相邻变化量最多为 $1$（橙线，分析 $f_1(i,f_2(i)+1)$ 得证）。

然后分析 $dp_{i,f(i)}$ 的来源发现其为 $f_1(i,f_2(i)) \cap \{f_2(1),f_2(2),...\}= f_3(i)$ 的点集，可以简单反证（绿+红+竖向单调性反证）。

接下来就简单了，把每个 $(i,f_2(i))$ 分到对应斜率为 $1$ 的直线的桶中，然后做一个单调栈保证每个桶内单调性，查询时在 $f_3(i)$ 对应桶上二分即可。

注意这里 $f_1,f_3$ 是映射直线点集，$f_2$ 是映射值。（当然写的可能不标准）

踩坑包括但不限于：以为 $dp_{i,f_2(i)}$ 单调递增，以为交集 $|f_3(i)|=1$，以为 $f_3(i)$ 天然单调…… 
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int inf=LONG_LONG_MAX/4ll;
int n;
map<int,int> dp[200001];
int cnt[200001];
int a[200001];
int las[200001];
int now;
bool chdp(int i,int j,int k){
	if(dp[i-k-1].find(j-k)==dp[i-k-1].end())return 0;
	if(a[i]-a[i-k-1]>=dp[i-k-1][j-k]){
		dp[i][j]=a[i]-a[i-k-1];
		return 1;
	}return 0;
}
vector<int> t[200001];
vector<int> ts[200001];
signed main(){
	cin>>n;
	dp[0][0]=0;
	for(int i=1;i<=n;i++)cin>>a[i],a[i]+=a[i-1];
	t[0].push_back(0);
	ts[0].push_back(0);
	for(int i=1,k=1;i<=n;i++,k++){
		int l=0,r=t[k-1].size()-1;
		while(l<r){
			int mid=(l+r+1)>>1;
			int x=t[k-1][mid];
			if(chdp(i,now,i-x-1))l=mid;
			else r=mid-1;
		}
		if(!chdp(i,now,i-t[k-1][l]-1)){
			now++,k--;
			int l=0,r=t[k-1].size()-1;
			while(l<r){
				int mid=(l+r+1)>>1;
				int x=t[k-1][mid];
				if(chdp(i,now,i-x-1))l=mid;
				else r=mid-1;
			}chdp(i,now,i-t[k-1][l]-1);
		}while(ts[k].size() && ts[k][ts[k].size()-1]>=dp[i][now]+a[i])t[k].pop_back(),ts[k].pop_back();
		t[k].push_back(i);
		ts[k].push_back(dp[i][now]+a[i]);
	}
	for(int i=0;i<n;i++){
		if(dp[n].find(i)!=dp[n].end()){
			cout<<i;
			break;
		}
	}
	return 0;
} 

```
