## 题意

在一个 $k$ 维的边长为 $m$ 的正方体中给定 $n$ 对坐标，求出曼哈顿距离 $\le{}d$ 的坐标的对数。

## 解法

看到这种寻找“某种元素对的数量”的题，我们一般会想到使用枚举法。

但是这道题的空间有 **3** 种不同的情况，应该怎么处理呢？

这就要使用**模板编程**的方法了。

模板是 C++ 中泛型编程的核心机制，能够使我们的代码轻松地进行复用和抽象。

考虑坐标节点结构：

```cpp
template<int k> struct node{
	int x[k];
};
```

此处的 `template` 关键字后面的花括号传入的是编译时期确定的模板参数，可以帮助我们在编译时对不同的坐标进行特化。

然后是 `solve()` 函数：

```cpp
template<int k> void solve(){
	int n,d,m;
	ull ans=0;
	cin>>n>>d>>m;
	vector<node<k>> a(n+9);
	for(int i=1;i<=n;i++){
		for(int j=0;j<k;j++) cin>>a[i].x[j];
	}
	for(int i=2;i<=n;i++){
		for(int j=1;j<i;j++) //check if the pair satisfies the condition...
	}
	cout<<ans;
}
```

对于不同的 `k`，`solve()` 会特化地使用不同的 `node` 进行数据存储。这其中大部分逻辑对于不同的 `k` 是可以复用的，除了检查是否符合条件的逻辑。

我们显然不想要因此写三遍 `solve()` 函数，因此考虑使用一个单独的 `check()` 函数对此进行特化：

```cpp
template<int k> bool check(auto x,auto y,auto d){
	switch(k){
		case 1:{
			return abs(x.x[0]-y.x[0])<=d;
			break;
		}
		case 2:{
			return abs(x.x[0]-y.x[0])+abs(x.x[1]-y.x[1])<=d;
			break;
		}
		case 3:{
			return abs(x.x[0]-y.x[0])+abs(x.x[1]-y.x[1])+abs(x.x[2]-y.x[2])<=d;
			break;
		}
	}
}
```

可以看到，我们在 `check` 中使用了一个 `switch case` 语句去检查 `k`。这种写法可以使对于不同 `k` 所使用的 `check()` 在编译时确定，避免了运行时判断使用不同的 `check()` 函数。

然后就完成了...

## AC Code

```cpp
#include<bits/stdc++.h>
using namespace std;
using uint=unsigned int;
using ull=unsigned long long;

template<int k> struct node{
	int x[k];
};

template<int k> bool check(auto x,auto y,auto d){
	switch(k){
		case 1:{
			return abs(x.x[0]-y.x[0])<=d;
			break;
		}
		case 2:{
			return abs(x.x[0]-y.x[0])+abs(x.x[1]-y.x[1])<=d;
			break;
		}
		case 3:{
			return abs(x.x[0]-y.x[0])+abs(x.x[1]-y.x[1])+abs(x.x[2]-y.x[2])<=d;
			break;
		}
	}
}

template<int k> void solve(){
	int n,d,m;
	ull ans=0;
	cin>>n>>d>>m;
	vector<node<k>> a(n+9);
	for(int i=1;i<=n;i++){
		for(int j=0;j<k;j++) cin>>a[i].x[j];
	}
	for(int i=2;i<=n;i++){
		for(int j=1;j<i;j++) ans+=check<k>(a[i],a[j],d);
	}
	cout<<ans;
}

signed main(){
	cin.tie(0)->sync_with_stdio(0);
	int k;
	cin>>k;
	switch(k){
		case 1: solve<1>(); break;
		case 2: solve<2>(); break;
		case 3: solve<3>(); break;
	}
	return 0;
}
```
[AC 记录](https://www.luogu.com.cn/record/259234917)

## 复杂度分析

时间复杂度 $O(n^2)$，空间复杂度 $O(n)$。
