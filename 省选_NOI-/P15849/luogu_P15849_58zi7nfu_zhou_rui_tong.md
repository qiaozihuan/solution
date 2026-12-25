## 问题
求 $ \max(f_1, f_2, f_3) - \min(f_1, f_2, f_3) \le k$ 的最大长度。
## 分析
首先，计算前缀和数组 $h_{i,j}$，表示颜色 $i$ 在前 $j$ 位一共有几个，其中 $i \in \{1,2,3\}$，$1 \le j \le n$。

因为大小关系不确定，而又只有三种颜色，不妨枚举三种颜色的六种大小关系。

以三种颜色数量从多到少依次为一二三为例。

令选取的的子段开头为 $i+1$，结尾为 $j$，这样部分和计算用是 $j$ 减去 $i$ 的。

由贪心的思路可以知道 $h_{1,j}-h_{1,i}=h_{3,j}-h_{3,i}+k$ 时答案最优。因为当 $h_{1,j}-h_{1,i}<h_{3,j}-h_{3,i}+k$ 时，一定可以向两边扩展。

于是得到了一下三个关系。

$$
h_{1,j}-h_{1,i} \ge h_{2,j}-h_{2,i}
$$

$$
h_{2,j}-h_{2,i} \ge h_{3,j}-h_{3,i}
$$

$$
h_{1,j}-h_{1,i}=h_{3,j}-h_{3,i}+k
$$

将 $k$ 移项得到 $h_{1,j}-h_{1,i}-k=h_{3,j}-h_{3,i}$，即 $h_{3,j}-h_{3,i}=h_{1,j}-h_{1,i}-k$。将这一个等式代入第二个不等式，将第二个不等式转变为 $h_{2,j}-h_{2,i} \ge h_{1,j}-h_{1,i}-k$。

此时的关系为以下三个式子。

$$
h_{1,j}-h_{1,i} \ge h_{2,j}-h_{2,i}
$$

$$
h_{2,j}-h_{2,i} \ge h_{1,j}-h_{1,i}-k
$$

$$
h_{1,j}-h_{1,i}-k=h_{3,j}-h_{3,i}
$$

对这三个式子进行移项，将和 $i$ 有关的放一边，和 $j$ 有关的放另一边，得到新的三个式子。

$$
h_{1,j}-h_{2,j} \ge h_{1,i}-h_{2,i}
$$

$$
h_{1,i}-h_{2,i} \ge h_{1,j}-h_{2,j}-k
$$

$$
h_{1,j}-h_{3,j}-k=h_{1,i}-h_{3,i}
$$

将第二个式子的 $k$ 移项得 $h_{1,i}-h_{2,i}+k \ge h_{1,j}-h_{2,j}$。这个式子与第一个式子都有 $h_{1,j}-h_{2,j}$，拼接起来得到 $h_{1,i}-h_{2,i}+k \ge h_{1,j}-h_{2,j} \ge h_{1,i}-h_{2,i}$。

此时只有两个式子。

$$
h_{1,i}-h_{2,i}+k \ge h_{1,j}-h_{2,j} \ge h_{1,i}-h_{2,i}
$$ 

$$
h_{1,j}-h_{3,j}-k=h_{1,i}-h_{3,i}
$$

对以上式子进行换元，令 $a_i=h_{1,i}-h_{2,i}$，$b_i=h_{1,i}-h_{3,i}$。

得到两个式子。

$$
a_i+k \ge a_j \ge a_i
$$

$$
b_j-k=b_i
$$

题目转化为求满足 $a_i+k \ge a_j \ge a_i$ 和 $b_j-k=b_i$ 的 $ \max(j - i) $。
## 代码实现
### 前缀和预处理
计算前缀和 $h_{i,j}$。

```cpp
for(int i=1;i<=n;i++){
	cin>>x;
	h[i][1]=h[i-1][1];
	h[i][2]=h[i-1][2];
	h[i][3]=h[i-1][3];
	h[i][x]++;
}
```
### 特殊情况
全部选取都是平衡的，特判输出 $n$。
```cpp
if(max({h[n][1],h[n][2],h[n][3]})-min({h[n][1],h[n][2],h[n][3]})<=k){
	cout<<n;
	return 0;
}
```

### 枚举数量大小关系
枚举两个，剩下一个用总和六去减算出来。
```cpp
for(int y=1;y<=3;y++){//枚举第二多
	for(int z=1;z<=3;z++){//最少
		if(y==z)continue;//一样跳过
		x=6-y-z;//计算最多的数
}
```

:::info[注]
以下的代码全在 $z$ 循环中实现。
:::

### 换元数组预处理
已经定义 $a_i=h_{1,i}-h_{2,i}$，$b_i=h_{1,i}-h_{3,i}$。

然而 $a_i$，$b_i$ 可能为负数，要对 $a_i$，$b_i$ 加上 $n$ 变为非负数，所以计算时 $a_i=h_{1,i}-h_{2,i}+n$，$b_i=h_{1,i}-h_{3,i}+n$。

最终范围如下。

$$
0 \le a_i \le 2 \times n
$$

$$
0 \le b_i \le 2 \times n
$$

```cpp
for(int i=0;i<=n;i++){
	a[i]=h[i][x]-h[i][y]+n;
	b[i]=h[i][x]-h[i][z]+n;
	l[b[i]].push_back(i);//下文所讲的分组
}
```

### 答案计算

因为 $b_j-k=b_i$，即 $b_i$ 的值和 $b_j$ 是绑死的，用动态数组 $l$ 按 $b_i$ 的值进行分组，存储 $b$ 为特定值的所有下标 $i$。
```cpp
l[b[i]].push_back(i);
```
既然 $b_i$ 的值和 $b_j$ 是绑死的，不妨枚举 $b_i$ 的值。可得 $b_j=b_i+k$ ，这样左端点在 $l_{b_i}$ 内，右端点在$l_{b_i+k}$ 内。

再用一个类似归并排序的双指针算法，对于一个右端点，先将左端点小于它的插入线段树，最后在 $a_i$ 合法区间内查找最小 $i$。

首先解决线段树。

已有 $a_i+k \ge a_j \ge a_i$，$i+1$ 和 $j$ 分别表示左右端点。将它拆开成两个不等式。

$$
a_i+k \ge a_j
$$

$$
a_j \ge a_i
$$

对 $a_i+k \ge a_j$ 的 $k$ 移项得到 $a_i \ge a_j-k$，与第二个不等式合并得到 $a_i$ 合法范围。

$$
a_j \ge a_i \ge a_j-k
$$

我们要在此区间内实现区间查询最小值。

```cpp
ll ans(int x,int l,int r,int q,int w){//l,r当前区间。q,w查询区间
	if(r<q||l>w)return oo;
	if(l>=q&&r<=w)return s[x];
	int m=(l+r)/2;
	return min(ans(x*2,l,m,q,w),ans(x*2+1,m+1,r,q,w));
}
```

显然，对于插入的左端点，要将第 $a_i$ 为与 $i$ 取最小值，即单点修改。

```cpp
void upd(int x,int l,int r,int q,ll z){
	if(r<q||l>q)return ;
	if(l==r&&l==q){
		s[x]=min(s[x],z);
		return ;
	}
	int m=(l+r)/2;
	upd(x*2,l,m,q,z);
	upd(x*2+1,m+1,r,q,z);
	s[x]=min(s[x*2],s[x*2+1]);
	return ;
}
```

同时，对于不同的 $b_j$，左端点也不同，要清空线段树，恢复无穷大。而又不能枚举整一棵线段树，只能将修改过的点赋为无穷大，即单点修改。

```cpp
void ass(int x,int l,int r,int q){
	if(r<q||l>q)return ;
	if(l==r&&l==q){
		s[x]=oo;
		return ;
	}
	int m=(l+r)/2;
	ass(x*2,l,m,q);
	ass(x*2+1,m+1,r,q);
	s[x]=min(s[x*2],s[x*2+1]);
	return ;
}
```

接着双指针计算答案。

```cpp
for(int i=0;i<=2*n-k;i++){//i是枚举的b[i]，所以左端点集合为l[i]，右端点集合为l[i+k]
	if(l[i].size()==0||l[i+k].size()==0)continue;//不存在合法左端点或右端点
	u=0;v=-1;//u是右端点当前下标，由于不用插入线段树或计算什么，直接从0开始。v是左端点已处理的最后下标，从-1开始
	while(1){
		if(v==l[i].size()-1||l[i][v+1]>l[i+k][u])u++;//左端点已经取完，或者要加入的新左端点在当前右端点的右侧
		else{
			v++;
			upd(1,0,2*n,a[l[i][v]],l[i][v]);//更新线段树，更新第a[l[i][v]]位的最小值。
		}
		if(u==l[i+k].size())break;//因为while内第一个if的判断，v不可能越界，只需检查u
		t=max(t,l[i+k][u]-ans(1,0,2*n,a[l[i+k][u]]-k,a[l[i+k][u]]));//l[i+k][u]是当前右端点，而我们之前令 i+1 为左端点，所以最后不用+1 
	}
}
```

## 完整代码
以上代码加上完整的清空和线段树初始化即可。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
ll n,k,x,h[200005][4],a[200005],b[200005],s[1600025],u,v,t,oo=1e7;
vector<ll> l[400005];
void upd(int x,int l,int r,int q,ll z){
	if(r<q||l>q)return ;
	if(l==r&&l==q){
		s[x]=min(s[x],z);
		return ;
	}
	int m=(l+r)/2;
	upd(x*2,l,m,q,z);
	upd(x*2+1,m+1,r,q,z);
	s[x]=min(s[x*2],s[x*2+1]);
	return ;
}
void ass(int x,int l,int r,int q){
	if(r<q||l>q)return ;
	if(l==r&&l==q){
		s[x]=oo;
		return ;
	}
	int m=(l+r)/2;
	ass(x*2,l,m,q);
	ass(x*2+1,m+1,r,q);
	s[x]=min(s[x*2],s[x*2+1]);
	return ;
}
ll ans(int x,int l,int r,int q,int w){
	if(r<q||l>w)return oo;
	if(l>=q&&r<=w)return s[x];
	int m=(l+r)/2;
	return min(ans(x*2,l,m,q,w),ans(x*2+1,m+1,r,q,w));
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		cin>>x;
		h[i][1]=h[i-1][1];
		h[i][2]=h[i-1][2];
		h[i][3]=h[i-1][3];
		h[i][x]++;
	}
	if(max({h[n][1],h[n][2],h[n][3]})-min({h[n][1],h[n][2],h[n][3]})<=k){
		cout<<n;
		return 0;
	}
	for(int i=1;i<=8*n+20;i++)s[i]=oo;
	for(int y=1;y<=3;y++){
		for(int z=1;z<=3;z++){
			if(y==z)continue;
			x=6-y-z;
			for(int i=0;i<=2*n;i++)l[i].clear();
			for(int i=0;i<=n;i++){
				a[i]=h[i][x]-h[i][y]+n;
				b[i]=h[i][x]-h[i][z]+n;
				l[b[i]].push_back(i);
			}
			for(int i=0;i<=2*n-k;i++){
				if(l[i].size()==0||l[i+k].size()==0)continue;
				u=0;v=-1;
				while(1){
					if(v==l[i].size()-1||l[i][v+1]>l[i+k][u])u++;
					else{
						v++;
						upd(1,0,2*n,a[l[i][v]],l[i][v]);
					}
					if(u==l[i+k].size())break;
					t=max(t,l[i+k][u]-ans(1,0,2*n,a[l[i+k][u]]-k,a[l[i+k][u]]));
				}
				for(int j=0;j<l[i].size();j++)ass(1,0,2*n,a[l[i][j]]);
			}
		}
	}
	cout<<t;
	return 0;
} 

```
