题目传送门：[P15188 [SWERC 2019] Pixels](https://www.luogu.com.cn/problem/P15188)

### 前置知识

- 异或方程组。

- `bitset`。

- 根号思想。

### 题目分析

首先这个十字开关就是一些异或依赖关系，尝试建异或方程组来高斯消元。

由这个 $n \times m \le 10^5$，我们得到 $\min(n,m) < \sqrt{10^5}$。下面默认 $n<\sqrt{10^5}$，读入的是 $m$ 行 $n$ 列。

跟 [P3164](https://www.luogu.com.cn/problem/P3164) 那篇 $O(\frac{n^3}{w})$ 的题解方法一样，我们可以将第一行的 $n$ 个元素作为未知量代进每行，具体地：

- 设第 $i$ 行第 $j$ 个元素被第一行 $n$ 个元素的异或状态为 $r_{i,j}$（是一个 $n$ 维 $01$ 数组），则有 $r_{i,j}=r_{i-1,j} \oplus r_{i,j-1} \oplus r_{i,j+1}$，若读入的目标状态 $s_{i,j}=1$，则 $r_{i,j}$ 的状态位也要再异或 $1$。

- 最终视第 $m+1$ 行为全 $0$，则可以用 $r_{m+1}$ 进行高斯消元，解出来第一行的可行状态。

解出来之后再用第一行的状态递推一遍，把每行的状态复原即可。

时间复杂度 $O(\dfrac{n^2m}{w})$，其中 $n < \sqrt{10^5},nm \le 10^5$。

### 代码实现

- 下面的代码空间复杂度为 $O(\dfrac{nm}{w})$。

- 下面的代码使用了 `vector<bool>`。

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=100005,lim=318;
int n,m;
bool type;
vector<bool>in[N],ans[N];
bitset<lim>a[lim],rec;
bool gauss(){
	int i,j,k,t;
	for(i=j=0;j<n;j++){
		for(t=i;t<n;t++)
			if(a[t][j])break;
		if(t==n){
			for(k=0;k<n;k++)a[k][j]=0;
			continue;
		}
		if(t>i)swap(a[i],a[t]);
		for(k=0;k<n;k++)
			if(k!=i&&a[k][j])a[k]^=a[i];
		i++;
	}
	while(i<n){
		if(a[i][n])return 1;
		i++;
	}
	return 0;
}
int main(){
	cin>>n>>m;
	if(n>m)type=1,swap(n,m);
	if(type){
		for(int i=0;i<m;i++)
			for(int j=0;j<n;j++){
				char c;
				cin>>c;
				in[i].push_back(c=='B');
			}
	}
	else{
		for(int j=0;j<n;j++)
			for(int i=0;i<m;i++){
				char c;
				cin>>c;
				in[i].push_back(c=='B');
			}
	}
	{
		bitset<lim>tmp[2][lim];
		for(int i=0;i<n;i++)a[i].set(i);
		for(int i=0;i<m;i++){
			for(int j=0;j<n;j++)tmp[0][j]=tmp[1][j];
			for(int j=0;j<n;j++)tmp[1][j]=a[j];
			for(int j=0;j<n;j++){
				a[j]^=tmp[0][j];
				if(j)a[j]^=tmp[1][j-1];
				if(j+1<n)a[j]^=tmp[1][j+1];
				if(in[i][j])a[j][n]=!a[j][n];
			}
		}
	}
	if(gauss()){
		cout<<"IMPOSSIBLE";
		return 0;
	}
	{
		bitset<lim>tmp[2];
		for(int i=0;i<n;i++)
			for(int j=0;j<n;j++)
				if(a[i][j]&&a[i][n])rec[j]=1;
		for(int i=0;i<m;i++){
			for(int j=0;j<n;j++)ans[i].push_back(rec[j]);
			tmp[0]=tmp[1],tmp[1]=rec;
			for(int j=0;j<n;j++){
				if(tmp[0][j])rec[j]=!rec[j];
				if(j&&tmp[1][j-1])rec[j]=!rec[j];
				if(j+1<n&&tmp[1][j+1])rec[j]=!rec[j];
				if(in[i][j])rec[j]=!rec[j];
			}
		}
	}
	if(type){
		for(int i=0;i<m;i++,cout<<'\n')
			for(int j=0;j<n;j++)cout<<(ans[i][j]?'P':'A')<<' ';
	}
	else{
		for(int j=0;j<n;j++,cout<<'\n')
			for(int i=0;i<m;i++)cout<<(ans[i][j]?'P':'A')<<' ';
	}
	return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/295385091)。
