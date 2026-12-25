[题目传送门](https://www.luogu.com.cn/problem/P17071)

### 题目分析

题目要求在一个函数图上找到一个路径使得该路径的点权组成的字符串的字典序最大。

### 思路

一种朴素的想法就是以每个点作为起点将所有的路径都遍历出来，比较它们的字典序取最大的，但是这么做就算剪枝在最坏情况下也是 $O(N^2)$ 的复杂度，在此题的限制下是过不了的，那么就需要考虑更高效的算法。

### 方法

因为是路径上的序列比较，所以很容易想到倍增。对于该题，我们可以使用类似**后缀数组 (SA)** 的思想来倍增求解。

我们可以从每个起点出发，通过倍增每次将其路径的字符串长度翻倍，排序求出这些字符串的字典序排名。

首先比较长度为 $2^0=1$ 的字符串。此时排名就是节点 $i$ 本身的权值。

接下来对于每个起点开始的长度为 $2^k$ 的字符串，它可以拆分为两个长度为 $2^{k-1}$ 的子串。根据这两个子串的排名来排当前字符串的排名，显然先比较前半段的排名再比后半段的排名就可以比较出当前字符串的排名了。

排完序后给它们分配从 $0$ 开始的排名编号，继续倍增递推。

倍增结束后，选择最终排名最大的点作为起点沿着图走 $N$ 步，累加路径上的数字作为答案即可。

时间复杂度：$O(N \log_2^2N)$。

实际上可以将 `sort` 排序换成基数排序实现 $O(N \log_2 N)$ 的复杂度，但这题 $O(N \log_2^2N)$ 也能过，所以为了方便就用 `STL` 的排序了。

最后附上代码：

### 代码

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=2e5+5,lg=19;
int t,n,g[N],v[N],up[lg][N],rk[N];
struct node{
	int r1,r2,id;
}p[N];
bool cmp(node a,node b){
	if(a.r1!=b.r1) return a.r1<b.r1;
	return a.r2<b.r2;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>t;
	for(int id=1;id<=t;id++){
		cin>>n;
		string a;cin>>a;
		for(int i=0;i<n;i++){
			v[i]=a[i]-'0';
			g[i]=((ll)i*i+1)%n;//建图
			up[0][i]=g[i];
			rk[i]=v[i];
		}
		for(int k=1;(1<<k)<n;k++){
			for(int i=0;i<n;i++) up[k][i]=up[k-1][up[k-1][i]];
			for(int i=0;i<n;i++){
				p[i].r1=rk[i];//前半段的排名
				p[i].r2=rk[up[k-1][i]];//后半段的排名
				p[i].id=i;
			}
			sort(p,p+n,cmp);
			int cnt=0;
			for(int i=0;i<n;i++){
				if(i>0&&(p[i].r1!=p[i-1].r1||p[i].r2!=p[i-1].r2))cnt++;
				rk[p[i].id]=cnt;
			}//分配排序编号
		}
		int bs=0;
		for(int i=0;i<n;i++){
			if(rk[i]>rk[bs]) bs=i;//找排名最大的起点
		}
		string ans="";
		ans.reserve(n);//预分配内存
		for(int i=0;i<n;i++){
			ans+=(char)(v[bs]+'0');
			bs=g[bs];
		}
		cout<<"Case #"<<id<<": "<<ans<<'\n';//输出答案
	}
}
```
