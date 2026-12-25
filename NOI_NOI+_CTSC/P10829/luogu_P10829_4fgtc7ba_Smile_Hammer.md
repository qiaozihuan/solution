### 前言

模拟赛遇到的，使用神秘小巧思做法通过了此题。  
此做法复杂度为 $O(n\log n)$。

### 正文

看到这个，先考虑考虑如何遍历 $k-{}$ 三元图。  
考虑从上到下遍历，如果我们能找出来第 $k$ 层的三元环那么就可以把环断掉后递归式的遍历。  
因为要在一个图上找环，考虑跑一次不让走回头路的 dfs 观察性质。  
![](https://cdn.luogu.com.cn/upload/image_hosting/vid945lq.webp) 
我们钦定上面这个三元环是第 $k$ 层的三元环，三个黑色的圈表示三个 $k-1$ 三元图。  
如上图，由于我们 dfs 要求不能走回头路，所以从只有蓝色和红色两种遍历顺序。
![](https://cdn.luogu.com.cn/upload/image_hosting/kj20tyhe.webp)
无论是以蓝色的顺序遍历还是红色顺序遍历，可以发现有且仅有一个点（同色箭头指向的点）的子树大小为 $3^{k-1}$。  
这样我们就确定了三元环上的一个点，不难发现当进入该子树时只有环上的另外两个点曾被 dfs 走过，这样我们就得到了第 $k$ 层的三元环。  
将三元环删掉，再递归的解决三个 $k-1$ 三元图即可遍历整图。  


我们在开始的时候判断点数边数是否合理，在递归的时候判断子树大小和找到的三元环是否两两有边即可解决此问题。

复杂度分析是平凡的，只需要在判断后停止遍历，那么一个图最多比相同大小的 $k-{}$ 三元图多遍历一遍。  
这个算法在三元图上遍历的复杂度是 $T(n)=3T(\frac{n}{3})+n$，套用主定理可得算法复杂度是 $O(n \log n)$ 的。  
根据前文，任意图的复杂度只会多遍历一遍，所以对于任意图，该做法的复杂度为 $O(n \log n)$。

### 代码

```
#include<bits/stdc++.h>
using namespace std;
vector<int>ve[1000009];
int fl[1000009],ft[1000009],sz[1000009],yb,eb,tb,ct=0;
map<pair<int,int> ,int>mp;
void dfs(int x,int y){
	ft[x]=ct,sz[x]=1;
	int l1=0,l2=0,tp=0;
	for(auto i:ve[x]){
		if(ft[i]==ct&&(!l1))l1=i;
		else if(ft[i]==ct&&(!l2))l2=i;
		else if(ft[i]==ct)tp=1;
	}
	for(auto i:ve[x]){
		if(fl[i]||ft[i]==ct)continue;
		dfs(i,y);
		sz[x]+=sz[i];
	}
	if(sz[x]==y&&(!tp))yb=x,eb=l1,tb=l2;
	else if(sz[x]==y){
		cout<<"ne";
		exit(0);
	}
}
int sov(int x,int z){
	if(!x)return 0;
	ct++;
	dfs(x,z/3);
	if(sz[x]!=z)return 0;
	if(z==1)return 1;
	int tp1=yb,tp2=eb,tp3=tb;
	if(!mp[{eb,tb}]){
		cout<<"ne";
		exit(0);
	}
	fl[x]=0;
	fl[tp1]=fl[tp2]=fl[tp3]=1;
	if(sov(tp1,z/3)&&sov(tp2,z/3)&&sov(tp3,z/3))return 1;
	return 0;
}
int main(){
	ios::sync_with_stdio(0);
	int a,b;
	cin>>a>>b;
	for(int i=1,x,y;i<=b;i++){
		cin>>x>>y;
		mp[{x,y}]=mp[{y,x}]=1;
		ve[x].push_back(y);
		ve[y].push_back(x);
	}
	int k=0,tp=a,pt=0;
	while(tp%3==0)pt+=tp,k++,tp/=3;
	if(tp!=1||pt!=b)cout<<"ne";
	else{
		if(sov(1,a))cout<<"da";
		else cout<<"ne";
	}
	cout<<'\n';
	for(int i=1;i<=a;i++)ve[i].clear(),fl[i]=ft[i]=0;
	return 0;
}
```
