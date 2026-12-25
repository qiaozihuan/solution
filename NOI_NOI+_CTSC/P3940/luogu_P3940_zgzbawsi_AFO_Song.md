# P3940 分组
## 题目大意
给你一个序列，将连续且不冲突的几个数分为一组，一组中还可以分为 $K$ 个小团体，求最少要分几组。

## 解题思路
先看题目的数据范围，发现 $K$ 只为 $1$ 或 $2$，想到分两种情况做。
### $K = 1$
使用贪心，把能分为一个组的尽量分一个组。如果发生冲突，直接再新建一个组。

再次观察数据，发现特殊的数字 $131072$，可以用**桶**存下，再通过计算发现 $131072 + 131072 = 512^2$ 可以在极短时间内判断一个数能否进入这个组。

**code**

```cpp
void cl(){ for(int kkk = 1; kkk <= tx;kkk++){tj[kkk] = 0;}return;}// 清除标记
void solve1(){
	for(int i = n; i >= 1; i--){ 
		tx = max(a[i],tx);
		for(int j = 1; j <= 540;j ++){
			if(((j*j) - a[i] >= 0)&&tj[(j*j) - a[i]] == 1){
				ans++;
				cl();
				tx = a[i]; 
				cnt[ans] = i;
				break;
			}
		}
		tj[a[i]] = 1;
	}
	cout << ans + 1 << "\n";
	for(int i = ans; i >= 1; i--){
		printf("%d ",cnt[i]);
	}
}
```
**注意：**
- 为了使字典序从小到大，需要**倒序枚举**，且在**枚举和输出**时都要倒序。
- 为减少清除的时间，需要记录一组的最大值。
- 在判断是否能进入前一组时要判断是否下标越界。

### $K = 2$（WA 68pts 解法）
继续贪心！！！

和 $K = 1$ 一样，能分一组就分一组，不能分的就尝试分到小团体内，标记数组再多开一个就可以了。

**code**

```cpp
for(int i = n; i >= 1; i--){
	tx = max(a[i],tx);
	if(k==1){
		for(int j = 1; j <= 540;j ++){
			if(((j*j) - a[i] >= 0)&&tj[(j*j) - a[i]] == 1){
				ans++;
				cl();
				tx = a[i];
				cnt[ans] = i;
				break;
			}
		}
		tj[a[i]] = 1;
	}
	else{
		bool t1=1,t2=1;// 记录是否能放入第一个或第二个小团体 
		for(int j = 1; j <= 540;j ++){
			if(((j*j) - a[i] >= 0)&&tj[(j*j) - a[i]] == 1){
				t1 = 0;
			}
			if(((j*j) - a[i] >= 0)&&tj2[(j*j) - a[i]] == 1){
				t2 = 0;
			}
			if(t2==0&&t1==0){// 如果都不能放入，直接添加新组 
				ans++;
				cl();
				cl2(); 
				tx = a[i];
				cnt[ans] = i;
				break;
			}
		}
		if(t2==0&&t1==0)continue;
		else if(t2==1&&t1 == 0){
			tj2[a[i]] = 1;
		}
		else{
			tj[a[i]] = 1;
		}
	}
}
cout << ans + 1 << "\n";
for(int i = ans; i >= 1; i--){
	printf("%d ",cnt[i]);
}
```
### $K = 2$（AC 解法）
![](https://cdn.luogu.com.cn/upload/image_hosting/eorftkbq.png)

经过不断~~卡评测~~尝试，发现前一个思路过不了（有可能是我太菜）。

考虑使用**种类并查集**，$1$ 到 $n$ 表示兔子的团体，$n+1$ 到 $2n$ 表示兔子的对立团体，和 $K = 1$ 时一样判断 $j^2 - a[i]$ 是否在同小团体中，如果在，就新建一组，此时清空标记、新增答案。同样的，需要倒序枚举和倒序输出。

**注意：$fa$ 数组要开两倍，还要特判是否有两个相同颜色的兔子。**

**AC code**
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,k;int ans;
int a[150005],fa[300005];
bool tj[300005];
vector<int>tj2[300005];
int tx,ts=1;
int cnt[150005];
int find(int x){// 并查集板子 
	if(fa[x]!= x&&fa[x])return fa[x] = find(fa[x]);
	else return x;
} 
void cl(){ for(int kkk = 1; kkk <= tx;kkk++){tj[kkk] = 0;}return;}

void cl2(int x){
	for(int j = n;j > x; j--){
		tj2[a[j]].clear();
	}
	ans++;
	cnt[ans] = x;
}
void solve2(){// K 等于 2
	for(int i =n; i >= 1; i--){
		for(int j = 1; j <= 520; j++){
			if((j*j) - a[i] >= 0&&!tj2[(j*j) - a[i]].empty()){
				for(int k = 0;k < tj2[(j*j) - a[i]].size();k++) {
					int tmp = find(tj2[(j*j) - a[i]][k]);
					if(find(i) == tmp){
						cl2(i);
					}
					else{
						fa[find(n+i)] = tmp;
						fa[find(tj2[(j*j) - a[i]][k]+n)] = find(i);
					}
				}
			} 
		}
		tj2[a[i]].push_back(i);
	}
	cout << ans + 1 << "\n";
	for(int i = ans; i >= 1; i--){
		printf("%d ",cnt[i]);
	}
}
void solve1(){
	for(int i = n; i >= 1; i--){
		tx = max(a[i],tx);
		if(k==1){// k 等于 1  
			for(int j = 1; j <= 540;j ++){
				if(((j*j) - a[i] >= 0)&&tj[(j*j) - a[i]] == 1){
					if(ts < k){
						ts++;
					}
					else{
						ts = 1;
						ans++;
						cl();
						tx = a[i];
						cnt[ans] = i;
						break;
					}
				}
			}
			tj[a[i]] = 1;
		}
	}
	cout << ans + 1 << "\n";
	for(int i = ans; i >= 1; i--){
		printf("%d ",cnt[i]);
	}
}
namespace s12321s{
	int main(){
		cin >> n >> k;
		for(int i = 1; i <= n; i++){
			scanf("%d",&a[i]);
		}
		if(k==1) {
			solve1();
		}
		else{
			solve2();
		}
		return 0;
	}
}
int main(){
	s12321s::main();
	return 0;
} 
```
马蜂太丑，不喜勿喷。
