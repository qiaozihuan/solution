## 题意简述
要求你需要输出一个字符串 $s$，约定 $[l,r]$ 表示  $s$ 从 $l$ 至 $r$ 的子串（下标从 $1$ 开始）。

对于给定两个数组 $p,q$，满足：

- 对于所有 $1 \le i\le n$，$[i-\frac{p_i}{2},i+\frac{p_i}{2}]$ 为回文串，若 $1\le i-\frac{p_i}{2}-1,i+\frac{p_i}{2}+1\le n$，则 $s_{i-\frac{p_i}{2}-1}\ne s_{i+\frac{p_i}{2}+1}$。
- 对于所有 $1 \le i< n$，$[i-\frac{q_i}{2}+1,i+\frac{q_i}{2}]$ 为回文串，若 $1\le i-\frac{q_i}{2},i+\frac{q_i}{2}+1\le n$，则 $s_{i-\frac{q_i}{2}}\ne s_{i+\frac{q_i}{2}+1}$。

## 做法描述
看到很多的回文子串，就可以想 manacher。
### 条件转换
首先，在 $s$ 的开头，结尾，每两个字符之间添加一个占位符 $\#$，就可以将条件转化为。

- 对于所有 $2 \le i\le 2n$ 且 $i$ 为偶数，$[i-p_i,i+p_i]$ 为回文串，若 $1 \le i-p_i-1,i+p_i+1\le 2n$，则 $s_{i-p_i-1}\ne s_{i+p_i+1}$。
- 对于所有 $2<i<2n$ 且 $i$ 为奇数，$[i-q_i,i+q_i]$ 为回文串，若 $1 \le i-q_i-1,i+q_i+1\le 2n$，则 $s_{i-q_i-1}\ne s_{i+q_i+1}$。

这样两个条件在形式上是一样的了，我们暂时只考虑第一种（第二种如法炮制）。
### 暴力做法
回文串是什么呢？相当于回文中心一定距离以内两侧的字符**相等**，考虑我们有很多次两个字符相等的操作，可以想到**并查集**。

具体的，对于所有 $2 \le i\le 2n$ 且 $i$ 为偶数，所有 $1\le j \le p_i$，$s_{i-j}=s_{i+j}$。

但是每次暴力将 $i-j$ 和 $i+j$ 在并查集连到一起是 $O(n^2)$ 的，反例是 $\texttt{aaaa\dots aa}$。
### 如何优化
我们用不同颜色的连线代表并查集的连边。

![](https://cdn.luogu.com.cn/upload/image_hosting/qhpn21wp.png)

如果有一个大的更新 $\text{pos},\text{len}$，现在要更新 $i$ 为中心的回文，那么一定会有一个对称的 $i'=2\text{pos}-i$，其已经将一部分连到一起了，我们可以跳过已连接的一部分即可。

即每次若 $i\le \text{pos}+\text{len}$，那么 $\text{st}=\min(p_{i'},\text{pos}+\text{len}-i)$，枚举 $j$ 就只需要从 $\text{st}+1$ 开始了。

并若 $\text{pos}+\text{len}<i+p_i$，将 $\text{pos}:=i,\text{len}:=p_i$。

由于每次 $\text{pos}+\text{len}$ 是递增的，那么时间复杂度为 $O(n)$ 的。

### 如何输出
定义一个 $\text{ans}$ 数组，$\text{ans}_i$ 表示如果 $i$ 为其所在连通块的代表元，表示这个连通块在答案中的字符。

将不等要求（$s_{i-p_i-1}\ne s_{i+p_i+1}$）记录下来，对于每个位置 $i$，令其在并查集上代表元为 $f_i$，则 $\text{ans}_{f_i}$ 取所有与其不等的节点的代表元的 $\text{ans}$（暂时没有即为 $0$）的 $\text{mex}$ 时，答案字典序最小（这个需要稍微理解一下）。

最后输出每个 $ans_{f_i}$ 即可。

由于不等关系数量不大于 $2n$，所以最后输出是 $O(\Sigma n)$ 的（不过我用了一个比较劣的 $O(\Sigma n\log n)$ 写法）。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int p[N],q[N];
int fa[N];
string alphabet=" abcdefghijklmnopqrstuvwxyz";
int Find(int x){
	if(fa[x]==x) return x;
	fa[x]=Find(fa[x]);
	return fa[x];
}
void Union(int x,int y){
//	cout<<"Union("<<x<<","<<y<<")\n";
	fa[Find(x)]=Find(y);
}
set<int> g[N];
int ans[N];
int main(){
	int n;
	cin>>n;
	for(int i=2;i<=2*n;i++) fa[i]=i;
	int pos=0,len=0;
	for(int i=2;i<=2*n;i+=2){
		cin>>p[i];
		if(i<=pos+len){
			int st=min(p[2*pos-i],pos+len-i);
			for(int j=st+1;j<=p[i];j++){
				Union(i-j,i+j);
			}
		}else{
			for(int j=1;j<=p[i];j++){
				Union(i+j,i-j);
			}
		}
		if(i+p[i]>pos+len){
			pos=i;
			len=p[i];
		}
	}
	
	pos=0,len=0;
	for(int i=3;i<2*n;i+=2){
		cin>>q[i];
		if(i<=pos+len){
			int st=min(q[2*pos-i],pos+len-i);
			
			for(int j=st+1;j<=q[i];j++){
				Union(i-j,i+j);
			}
		}else{
			for(int j=1;j<=q[i];j++){
				Union(i+j,i-j);
			}
		}
		if(i+q[i]>pos+len){
			pos=i;
			len=q[i];
		}
	}
	for(int i=2;i<=2*n;i+=2){
		if(i-p[i]-1<2) continue;
		if(i+p[i]+1>2*n) continue;
		int fx=Find(i-p[i]-1),fy=Find(i+p[i]+1);
		g[fx].insert(fy);
		g[fy].insert(fx);
	}
	for(int i=3;i<2*n;i+=2){
		if(i-q[i]-1<2) continue;
		if(i+q[i]+1>2*n) continue;
		int fx=Find(i-q[i]-1),fy=Find(i+q[i]+1);
		g[fx].insert(fy);
		g[fy].insert(fx);
	}
	for(int i=2;i<=2*n;i+=2){
		int fi=Find(i);
		if(!ans[fi]){
			ans[fi]=1;
			set<int> st;
			for(int j:g[fi]){
				st.insert(ans[Find(j)]);
			}
			while(st.count(ans[fi])!=0) ans[fi]++;
		}
		
		cout<<alphabet[ans[fi]];
	}
	cout<<"\n";
}
```

没想到瓶颈在于输出。
