[题目传送门](https://www.luogu.com.cn/problem/P3279)

# 题目大意

给出四个信息：
1. 字符串长度
2. 字符串只由小写字母组成
3. 以每个字符为中心的最长回文串长度
4. 以每两个相邻字符的间隙为中心的最长回文串长度

构造满足上面信息的字典序最小的字符串。

# 思路分析

考虑使用 Manacher 的思想。

用并查集维护一定相等的字符，建边维护一定不等的字符。

类比 Manacher 在相邻字符间插入 `#` 统一奇回文串与偶回文串的情况，我们也可以将第 $3$ 条信息与第 $4$ 条信息穿插着整合起来（参考 Manacher 的结果），省掉分类讨论。设整合后第 $i$ 位存储的数为 $d_i$。

我们维护最靠右的子回文串的边界 $[l,r]$，设当前枚举到第 $i$ 位，$[l,r]$ 的中点为 $mid$，$i$ 关于 $mid$ 的对称点为 $i'$。

对于 $i$ 两边在 $[l,r]$ 中的部分，容易发现这部分已经被 $i'$ 和 $mid$ 共同处理过了，所以只需要处理 $i$ 两边在 $[l,r]$ 外的部分，暴力拓展即可。最后再在 $i$ 两边最靠外的一对由 $i$ 确定的相等的字符的外面一对建边表示不等，就可以完成第一步了!

所有的关系都处理好之后，就贪心的构造字典序最小的字符串。

具体的，对于某个字符 $s_i$： 如果与它一定相同的字符中已经有确定的了（设其为 $s_j$），那么直接令 $s_i \gets s_j$；否则排除与它一定不同的字符，选择第一个可用的最小字符。

个人觉得这是一道好题，可以让我们更深刻地理解 Manacher 的思想，还可以当反向 Manacher 的模版题 ~~（所以这么好的题为什么没人做呢？）~~。

# [AC](https://www.luogu.com.cn/record/259888399) Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int n,a[N];
char ans[N],p[N];
struct dsu{//并查集，不知道为啥什么数据结构我都喜欢写成结构体
	int f[N];
	void init(int n){for(int i=0;i<=n;i++)f[i]=i;}
	int find(int x){return f[x]==x?x:f[x]=find(f[x]);}
	void merge(int x,int y){f[find(x)]=find(y);}
}d;
vector<int>ed[N];
void add(int u,int v){
	ed[u].push_back(v),ed[v].push_back(u);
}
void rehcanam(){//车拉马
	for(int i=1,l=1,r=0;i<n;i++){
		int x=min(r-i,a[l+r-i])+1;
		for(int j=x;j<=a[i];j++)if((i-j)%2==0)d.merge(i-j>>1,i+j>>1);
		if(i+a[i]>r)
			l=i-a[i],r=i+a[i];
		add(i-a[i]-1>>1,i+a[i]+1>>1);
	}
}
void make_ans(){
	char x='a'-1;
	for(int i=1;i<=n;i++){
		int f=d.find(i);
		if(p[f])
			ans[i]=p[f];
		else{
			int c[128];
			for(int j='a';j<='z';j++)c[j]=1;
			for(auto j:ed[i])
				c[p[d.find(j)]]=0;
			for(int j='a';j<='z';j++)
				if(c[j]){
					ans[i]=p[f]=j;
					break;
				}
		}
	}
}
int main(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i*2];
	for(int i=1;i<n;i++)cin>>a[i*2+1];
	n=n*2+1,d.init(n);
	rehcanam(),n>>=1;
	make_ans();
	for(int i=1;i<=n;i++)
		cout<<ans[i];
	return 0;
}
```
