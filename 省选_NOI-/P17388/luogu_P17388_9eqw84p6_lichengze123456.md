# 题解 [PacNW 2025] Server Room
## 思路讲解
首先我们直接考虑去掉关不掉的服务器，只要关不掉，四周的也永远无法打开，所以我们一开始就直接将所有强制开启的服务器的四周服务器卸掉，直接设置为0，包括强制开启的。

接着我们写了一个暴力 dp 。

设 $b$ 为当前行的二进制开机状态，第 $j$ 位为 $1$ 表示第 $i$ 行第 $j$ 列最终开启。

- $dp1[i][b]$ ：处理到第 $i$ 行，且第 $i$ 行最终开机状态为 $b$ 时，最多能新开启的服务器数量。

- $dp2[i][b]$ ：在 $dp1[i][b]$ 取得最大值的前提下，对应的方案数。

转移方面就简单了，枚举本层与上一层的状态分别判断是否有连续的 $1$ ，以及为 $1$ 的位置是否有服务器，再判断两行合并会不会有 $1$ 相邻。直接上暴力代码。

## 暴力代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=998244353;
int n,m,z[405][405],sta[405],ans1,ans2;
vector<vector<int>> dp1;
vector<vector<int>> dp2;
int cn(int x){
	int ret=0;
	while(x){
		ret+=(x&1);
		x>>=1;
	}
	return ret;
}
bool valid(int x){
	return (x&(x<<1))==0;
}
string print(int x){
	string ss;
	for(int i=0;i<m;i++){
		ss.push_back((x&1)+'0');
		x>>=1;
	}
	return ss;
}
int main(){
	cin>>n>>m;
	for(int i=0;i<n;i++){
		for(int j=0;j<m;j++){
			char ch;
			cin>>ch;
			z[i][j]=ch-'0';//输入 
		}
	}
	dp1.resize(n);//动态长度 
	dp2.resize(n);
	for(int i=0;i<n;i++){
		dp1[i].resize(1<<m);
		dp2[i].resize(1<<m);
		for(int j=0;j<m;j++){
			if(z[i][j]==2){//对于为2的直接删除四周的 
				if(i)z[i-1][j]=0;
				if(j)z[i][j-1]=0;
				if(i<n-1)z[i+1][j]=0;
				if(j<m-1)z[i][j+1]=0;
			}
		}
	}
	for(int i=0;i<n;i++){
		for(int j=0;j<m;j++){
			if(z[i][j]==1)sta[i]|=(1<<j);//2不会记录，提前储存每一层的可开启服务器 
		}
	}
	for(int i=0;i<(1<<m);i++){
//初始化第一层，只有合法的可以，valid左移然后与可以快速判断相邻的1，(i&sta[0])==i判断为1的地方是不是都是有服务器的
		if(valid(i)&&(i&sta[0])==i){ 
			dp1[0][i]=cn(i);//统计1的个数即打开服务器的个数 
			dp2[0][i]=1;//方案数为1 
		}
	}
	for(int i=1;i<n;i++){//枚举层 
		for(int b=0;b<(1<<m);b++){//枚举当前层状态 
			if(!valid(b)||(b&sta[i])!=b)continue;//提前判断合理性 
			for(int a=0;a<(1<<m);a++){//枚举上一层 
				if(!valid(a)||(a&sta[i-1])!=a)continue;//合理性 
				if(a&b)continue;//如果有交集，也就是上下服务器同时开启 
				int x=dp1[i-1][a]+cn(b);//统计服务器开启数量 
				int y=dp2[i-1][a];//统计方案数 
				if(x>dp1[i][b]){//替代原本状态 
					dp1[i][b]=x;
					dp2[i][b]=y;
				}else if(x==dp1[i][b]){//合并原本状态 
					dp2[i][b]=(dp2[i][b]+y)%mod;
				}
			}
		}
	}
	for(int i=0;i<(1<<m);i++){//枚举最后一层统计答案 
		if(ans1<dp1[n-1][i]){//替代原本状态 
			ans1=dp1[n-1][i]; 
			ans2=dp2[n-1][i];
		}else if(ans1==dp1[n-1][i]){//合并原本状态 
			ans2=(ans2+dp2[n-1][i])%mod;
		}
	}
	cout<<ans1<<" "<<ans2;//输出 
	return 0;
}
```

## 优化
计算时间，我们直接精打细算。额其实不用算了，枚举状态就已经炸了。可以发现当 $m>n$ 的时候会很劣。所以我们在这种情况下交换 $n,m$ 并且斜着翻转矩阵。大致代码如下
```cpp
cin>>n>>m;
if(n<m){//翻转
	for(int i=0;i<n;i++){
		for(int j=0;j<m;j++){
			char ch;
			cin>>ch;
			z[j][i]=ch-'0';//z[j][i]相对于z[i][j]
		}
	}
	swap(n,m);
}else{//不翻转
	for(int i=0;i<n;i++){
		for(int j=0;j<m;j++){
			char ch;
			cin>>ch;
			z[i][j]=ch-'0';//不变
		}
	}
}
```
这个类似于根号分治题目说明 $nm≤400$ 那么我们就可以这样控制新的 $m≤20$ 。

现在就可以算时间复杂度为 $O(n \cdot 4^m)$ 。还是炸飞。算一下 $4^{20} = (2^{20})^2 = 1048576^2 = 1099511627776$ 不计算 $n$ 都不行了，然后我们发现一个严重的问题， `valid` 去除了很多状态，这些状态仍然会遍历到，所以第一个优化是预处理不会出现 $1$ 相邻的所有基础合法的状态，在 $m=20$ 的时候只会有 $17711$ 个，现在一下子就到了大概 $6\times10^9$ 但是可以过，不知道为什么。
## 正解代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=998244353;
int n,m,z[405][405],sta[405],ans1,ans2;
vector<int> st;
vector<int> si;
vector<vector<int>> dp1;
vector<vector<int>> dp2;
int cn(int x){
	int ret=0;
	while(x){
		ret+=(x&1);
		x>>=1;
	}
	return ret;
}
string print(int x){
	string ss;
	for(int i=0;i<m;i++){
		ss.push_back((x&1)+'0');
		x>>=1;
	}
	return ss;
}
int main(){
	cin>>n>>m;
	if(n<m){//优化1 
		for(int i=0;i<n;i++){
			for(int j=0;j<m;j++){
				char ch;
				cin>>ch;
				z[j][i]=ch-'0';
			}
		}
		swap(n,m);
	}else{
		for(int i=0;i<n;i++){
			for(int j=0;j<m;j++){
				char ch;
				cin>>ch;
				z[i][j]=ch-'0';
			}
		}
	}
	for(int i=0;i<(1<<m);i++){//优化2 
		bool flag=1;
		for(int j=0;j<m-1;j++){
			if((i&(1<<j))&&(i&(1<<(j+1)))){//效果一样但是可能略慢一点
				flag=0;
				break;
			}
		}
		if(flag){
			st.push_back(i);
			si.push_back(cn(i));//顺便计算1的个数 
		}
	}
	dp1.resize(n);
	dp2.resize(n);
	for(int i=0;i<n;i++){
		dp1[i].resize(st.size());
		dp2[i].resize(st.size());
		for(int j=0;j<m;j++){
			if(z[i][j]==2){
				if(i)z[i-1][j]=0;
				if(j)z[i][j-1]=0;
				if(i<n-1)z[i+1][j]=0;
				if(j<m-1)z[i][j+1]=0;
			}
		}
	}
	for(int i=0;i<n;i++){
		for(int j=0;j<m;j++){
			if(z[i][j]==1)sta[i]|=(1<<j);
		}
	}
	for(int i=0;i<st.size();i++){
		if((st[i]&sta[0])==st[i]){
			dp1[0][i]=si[i];
			dp2[0][i]=1;
		}
	}
	for(int i=1;i<n;i++){
		for(int b=0;b<st.size();b++){//高效枚举 
			if((st[b]&sta[i])!=st[b])continue;//大概率在这种情况跳过使得代码水过
			for(int a=0;a<st.size();a++){
				if((st[a]&sta[i-1])!=st[a])continue;
				if(st[a]&st[b])continue;
				int x=dp1[i-1][a]+si[b];
				int y=dp2[i-1][a];
				if(x>dp1[i][b]){
					dp1[i][b]=x;
					dp2[i][b]=y;
				}else if(x==dp1[i][b]){
					dp2[i][b]=(dp2[i][b]+y)%mod;
				}
			}
		}
	}
	for(int i=0;i<st.size();i++){
		if(ans1<dp1[n-1][i]){
			ans1=dp1[n-1][i];
			ans2=dp2[n-1][i];
		}else if(ans1==dp1[n-1][i]){
			ans2=(ans2+dp2[n-1][i])%mod;
		}
	}
	cout<<ans1<<" "<<ans2;
	return 0;
}
```
## 更进一步的优化
进一步我们将矛头指向 `if(st[a]&st[b])continue;` , 不妨直接进一步预处理两行的可行情况，具体的就是相邻两行合法情况可以直接预处理进一个数组，然后转移就枚举这个数组然后只用判断为 $1$ 的地方是否有服务器就可以了。然后计算时间，这个数组大概有 $27304197$ 个元素，再算上 $n$ 的 $20$ 只有 $546083940$ 大概 $5\times10^8$ 。再加上预处理的 $17711\times17711=313679521$ 最终等于 $859763461$ 剩下的 `st` 预处理忽略不计，所以我们估计一下 $9\times10^8$ 。我们按照一秒 $5\times10^8$ 来算 $2s$ 左右就搞定，算上其它的常数大概单个数据 $3s$ 一定没问题，然后就是代码实现。
## 最终代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=998244353;
struct S{
	int a,b;
};
vector<S> g;
int n,m,z[405][405],sta[405],ans1,ans2;
vector<int> st;
vector<int> si;
vector<vector<int>> dp1;
vector<vector<int>> dp2;
int cn(int x){
	int ret=0;
	while(x){
		ret+=(x&1);
		x>>=1;
	}
	return ret;
}
string print(int x){
	string ss;
	for(int i=0;i<m;i++){
		ss.push_back((x&1)+'0');
		x>>=1;
	}
	return ss;
}
int main(){
	cin>>n>>m;
	if(n<m){
		for(int i=0;i<n;i++){
			for(int j=0;j<m;j++){
				char ch;
				cin>>ch;
				z[j][i]=ch-'0';
			}
		}
		swap(n,m);
	}else{
		for(int i=0;i<n;i++){
			for(int j=0;j<m;j++){
				char ch;
				cin>>ch;
				z[i][j]=ch-'0';
			}
		}
	}
	for(int i=0;i<(1<<m);i++){
		if((i&(i<<1))==0){
			st.push_back(i);
			si.push_back(cn(i));
		}
	}
//	cout<<st.size();
	for(int i=0;i<st.size();i++){
		for(int j=i;j<st.size();j++){//初始化相邻的情况 
			if((st[i]&st[j])==0)g.push_back({i,j});//存入g 
		}
	}
//	cout<<g.size();
	dp1.resize(n);
	dp2.resize(n);
	for(int i=0;i<n;i++){
		dp1[i].resize(st.size());
		dp2[i].resize(st.size());
		for(int j=0;j<m;j++){
			if(z[i][j]==2){
				if(i)z[i-1][j]=0;
				if(j)z[i][j-1]=0;
				if(i<n-1)z[i+1][j]=0;
				if(j<m-1)z[i][j+1]=0;
			}
		}
	}
	for(int i=0;i<n;i++){
		for(int j=0;j<m;j++){
			if(z[i][j]==1)sta[i]|=(1<<j);
		}
	}
	for(int i=0;i<st.size();i++){
		if((st[i]&sta[0])==st[i]){
			dp1[0][i]=si[i];
			dp2[0][i]=1;
		}
	}
	for(int i=1;i<n;i++){
		for(auto k:g){//直接枚举 
			int a=k.a,b=k.b;//从g里面读取 
			if(!((st[a]&sta[i-1])!=st[a]||(st[b]&sta[i])!=st[b])){//懒得改了 
				int x,y;
				x=dp1[i-1][a]+si[b];
				y=dp2[i-1][a];
				if(x>dp1[i][b]){
					dp1[i][b]=x;
					dp2[i][b]=y;
				}else if(x==dp1[i][b]){
					dp2[i][b]=(dp2[i][b]+y)%mod; 
				}
			}
			if(a==b)continue;//特判一样的不能重复转移，不要问我为什么调了那么久没找到 
			swap(a,b);//只枚举了一半，另外一半这样可以节省空间 
			if(!((st[a]&sta[i-1])!=st[a]||(st[b]&sta[i])!=st[b])){//同上 
				int x,y;
				x=dp1[i-1][a]+si[b];
				y=dp2[i-1][a];
				if(x>dp1[i][b]){
					dp1[i][b]=x;
					dp2[i][b]=y;
				}else if(x==dp1[i][b]){
					dp2[i][b]=(dp2[i][b]+y)%mod; 
				}
			}
		}
	}
	for(int i=0;i<st.size();i++){
		if(ans1<dp1[n-1][i]){
			ans1=dp1[n-1][i];
			ans2=dp2[n-1][i];
		}else if(ans1==dp1[n-1][i]){
			ans2=(ans2+dp2[n-1][i])%mod;
		}
	}
	cout<<ans1<<" "<<ans2;
	return 0;
}
```
## 总结
大体上就是暴力转移通过去除多余循环造成的无效判断。使得代码在常数上得到了优化。
