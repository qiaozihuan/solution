## 前言：

~~由于这题数据过水，本蒟蒻做法仅供参考（常数太大的平方级做法）~~

为了方便 ```int``` 存储答案，下文代码一律存储的是答案的两倍。

## 正文：

### 第一步：

嗯，三角形面积是很好算的，尤其是等腰三角形的面积，困难点是**去重**。

由于输入坐标均为整数，重叠的最小单位也就是半个单位的面积（边长为 ```1``` 个单位的三角形），因此可以分割为多个三角形和正方形，想到最的暴力做法如下：

把每个三角形在每个整数坐标分割，然后标记（```0``` 表示该单位面积内没有三角形覆盖，```1``` 表示覆盖了一个三角形，```2``` 表示覆盖了一个正方形），由于开不下标记数组，我们暴力地使用 ```map``` 解决。

```
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
int a[10001],b[10001],m[10001];
int ans=0;
map<pair<int,int>,int>mp;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0); 
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i]>>m[i];
		for(int j=b[i];j<b[i]+m[i];j++){
			for(int k=a[i];k<a[i]+b[i]+m[i]-j;k++){
				if(k==a[i]+b[i]+m[i]-j-1){
					if(mp[{k,j}]==0){
						mp[{k,j}]=1;
						ans++;
					}
				}else{
					if(mp[{k,j}]==0){
						mp[{k,j}]=2;
						ans+=2;
					}else if(mp[{k,j}]==1){
						mp[{k,j}]=2;
						ans++;
					}
				}
			}
		}
	}
	cout<<ans/2;
	if(ans%2)cout<<".5\n";
	else cout<<".0\n";
	return 0;
}
```

时间复杂度 $O(Nd^2\log(Nd^2))$，居然骗了 $10$ 分！（暴力真不好写）

### 第二步：

在此基础上修改，我们发现完全不需要分割得这么细，我们可以只分割所有**三角形的直角顶点的坐标**，我们完全可以通过计算每个分割的格子内的面积和来达到去重（离散化的思想）。

不同的是，我们不再用数代表简单的状态，而是用数来代表**以当前坐标作为直角顶点的三角形的边长最大值**，因为如果两个三角形顶点坐标相同，显然边长短的会被边长长的完全覆盖，可以忽略了。

我们从左到右、从下到上便利所有分割的格子，而超出格子的部分呢？一定是最多两个新的位于上方或右方的分割的格子顶点的三角形。如果新三角形超过了新的分割的格子，那么可以继续变成小三角形，直到不超出格子。

嗯，$N^2$ 的空间用于分割格子，```int``` 开得下，答案得开 ```long long```（数据过水，不开也行）。

```
#include<bits/stdc++.h>
using namespace std;
int n;
int a[10004],aa[10004];
int b[10004],bb[10004];
int m[10004];
int mp[10004][10004];
map<int,int>ysx,ysy;
int xid,yid;
int fysx[10004],fysy[10004];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0); 
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i]>>m[i];
		aa[i]=a[i],bb[i]=b[i];
	}
	sort(aa+1,aa+n+1);
	sort(bb+1,bb+n+1);
	ysx[aa[1]]=++xid;
	fysx[xid]=aa[1];
	for(int i=2;i<=n;i++){
		if(aa[i]!=aa[i-1]){
			ysx[aa[i]]=++xid;
			fysx[xid]=aa[i];
		}
	}
	ysy[bb[1]]=++yid;
	fysy[yid]=bb[1];
	for(int i=2;i<=n;i++){
		if(bb[i]!=bb[i-1]){
			ysy[bb[i]]=++yid;
			fysy[yid]=bb[i];
		}
	}
	for(int i=1;i<=n;i++){
		int nowx=ysx[a[i]],nowy=ysy[b[i]];
		mp[nowx][nowy]=max(mp[nowx][nowy],m[i]);
	}
	long long ans=0;
	for(int i=1;i<=xid;i++){
		for(int j=1;j<=yid;j++){
			int now=mp[i][j];
			if((fysx[i]+now>fysx[i+1]&&i!=xid)&&(fysy[j]+now>fysy[j+1]&&j!=yid)){
				if(now>=fysx[i+1]-fysx[i]+fysy[j+1]-fysy[j])ans+=(fysx[i+1]-fysx[i])*(fysy[j+1]-fysy[j])*2;
				else ans+=(fysx[i+1]-fysx[i])*(fysy[j+1]-fysy[j])*2-(fysx[i+1]-fysx[i]+fysy[j+1]-fysy[j]-now)*(fysx[i+1]-fysx[i]+fysy[j+1]-fysy[j]-now);
				mp[i+1][j]=max(mp[i+1][j],now-(fysx[i+1]-fysx[i]));
				mp[i][j+1]=max(mp[i][j+1],now-(fysy[j+1]-fysy[j]));
				continue;
			}
			if(fysx[i]+now>fysx[i+1]&&i!=xid){
				ans+=(now+now-(fysx[i+1]-fysx[i]))*(fysx[i+1]-fysx[i]);
				mp[i+1][j]=max(mp[i+1][j],now-(fysx[i+1]-fysx[i]));
				continue;
			}
			if(fysy[j]+now>fysy[j+1]&&j!=yid){
				ans+=(now+now-(fysy[j+1]-fysy[j]))*(fysy[j+1]-fysy[j]);
				mp[i][j+1]=max(mp[i][j+1],now-(fysy[j+1]-fysy[j]));
				continue;
			}
			ans+=now*now;
		}
	}
	cout<<ans/2;
	if(ans%2)cout<<".5\n";
	else cout<<".0\n";
	return 0;
}
```

时间复杂度 $O(N^2)$，居然有 $90$ 分！（同样不太好写）

### 第三步：

注意到时间达标，空间不够，而又注意到空间不够是超出分割格子的新三角形占据了。

那么，我们可以使用扫描线的思想，只便利横坐标，用一维数组操作向右扩展，用 ```vector``` 记录上一个横坐标拓展到这个横坐标的新三角形，解决了空间问题。

时间复杂度 $O(N^2)$ 不变。

（恭喜你通过了此题！）

```
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
int a[10001],aa[10001];
int b[10001],bb[10001];
int m[10001];
vector<pair<int,int>> v[10001],lst;
int mp[10001];
map<int,int>ysx,ysy;
int xid,yid;
int fysx[10001],fysy[10001];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0); 
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i]>>m[i];
		aa[i]=a[i],bb[i]=b[i];
	}
	sort(aa+1,aa+n+1);
	sort(bb+1,bb+n+1);
	ysx[aa[1]]=++xid;
	fysx[xid]=aa[1];
	for(int i=2;i<=n;i++){
		if(aa[i]!=aa[i-1]){
			ysx[aa[i]]=++xid;
			fysx[xid]=aa[i];
		}
	}
	ysy[bb[1]]=++yid;
	fysy[yid]=bb[1];
	for(int i=2;i<=n;i++){
		if(bb[i]!=bb[i-1]){
			ysy[bb[i]]=++yid;
			fysy[yid]=bb[i];
		}
	}
	for(int i=1;i<=n;i++){
		int nowx=ysx[a[i]],nowy=ysy[b[i]];
		v[nowx].push_back({nowy,m[i]});
	}
	int ans=0;
	for(int i=1;i<=xid;i++){
		for(int j=1;j<=yid;j++){
			mp[j]=0;
		}
		for(auto x:v[i]){
			mp[x.first]=max(mp[x.first],x.second);
		}
		for(auto x:lst){
			mp[x.first]=max(mp[x.first],x.second);
		}
		lst.clear();
		for(int j=1;j<=yid;j++){
			int now=mp[j];
			if((i!=xid&&fysx[i]+now>fysx[i+1])&&(j!=yid&&fysy[j]+now>fysy[j+1])){
				if(now>=fysx[i+1]-fysx[i]+fysy[j+1]-fysy[j])ans+=(fysx[i+1]-fysx[i])*(fysy[j+1]-fysy[j])*2;
				else ans+=(fysx[i+1]-fysx[i])*(fysy[j+1]-fysy[j])*2-(fysx[i+1]-fysx[i]+fysy[j+1]-fysy[j]-now)*(fysx[i+1]-fysx[i]+fysy[j+1]-fysy[j]-now);
				lst.push_back({j,now-(fysx[i+1]-fysx[i])});
				mp[j+1]=max(mp[j+1],now-(fysy[j+1]-fysy[j]));
				continue;
			}
			if(i!=xid&&fysx[i]+now>fysx[i+1]){
				ans+=(now+now-(fysx[i+1]-fysx[i]))*(fysx[i+1]-fysx[i]);
				lst.push_back({j,now-(fysx[i+1]-fysx[i])});
				continue;
			}
			if(j!=yid&&fysy[j]+now>fysy[j+1]){
				ans+=(now+now-(fysy[j+1]-fysy[j]))*(fysy[j+1]-fysy[j]);
				mp[j+1]=max(mp[j+1],now-(fysy[j+1]-fysy[j]));
				continue;
			}
			ans+=now*now;
		}
	}
	cout<<ans/2;
	if(ans%2)cout<<".5\n";
	else cout<<".0\n";
	return 0;
}
```

## 后记：

写得好丑啊，这都是啥丑陋的边界判断式子啊（这个应该没人不会推吧）。最后喜提倒数第二劣解，常数太大，稍微卡卡就会超时！
