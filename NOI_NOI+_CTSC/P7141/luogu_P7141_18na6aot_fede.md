# 正文

## 分析

看完题目，就会有一个及其朴素的贪心：

- 奇偶列的 `01` 交错排列，就类似这样：
  ```
  1010
  0101
  1010
  0101
  1010
  0101
  1010
  0101
  0010
  0100
  0010
  0100
  ```
这种做法看似很正确，但也很好叉。

如果我的测试数据是：
```
5 4
3 1 1 3
```
~~阁下又如何应对呢？~~

显然，这种贪心是有问题的，但却也具有很强的启发意义。

构造手搓一些例子，我们可以很容易的发现，当 $n$ 是偶数时，这种贪心是完全可以解决的。

问题出现在 $n$ 是奇数的情况上。

但是有时候 $n$ 是奇数的情况有时适用我们的贪心方法……

我们在构造的过程中，很容易发现有一些列是固定的，例如 `101010101`，此时 $a_i=\lceil \frac{n}{2}\rceil$。

这种**固定列**的存在干扰了我们的贪心策略。

然而有些**固定列**却不会产生干扰：   
这种情况处在两个**固定列**中间还有奇数列，理由显然，**固定列**本就处于贪心策略的方案中。

所以我们就找到了问题的核心：

**两个固定列中间存在偶数列怎么处理**。

## 思路

事实上，解决**固定列**中间存在偶数列的问题~~需要我们发扬人类智慧……~~

第一种思考：将偶数列转化为好做的奇数列。经时间检验，难做……

第二种思考：从**固定列**两侧同时交替处理。经时间检验，难做……

第三种思考：……

第 $N$ 种思考：直接放弃原本贪心策略，诞生一种新的放置策略。

> 既然不能实现，就摆脱思维的怪圈。

**考虑如果能放都先放在上侧，如果不能放再放在下侧**。

为什么正确？

- 事实上，这种策略通过上侧放置完可以让下一列下侧的可放位置更多，下一列也就有更多的机会成功放置。

总结一下总共出现了四种情况，按这四种情况分讨即可（$n$ 的奇偶性，有无**固定列**，**固定列**中间列数的奇偶性）。

判无解的情况就很简单了，不再过多阐述。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int N=1e6+10;
const int M=2e3+4;
const int mod=1e9+7;
const int inf=1e17;
struct node{
	int x;
	int id;
};
int n,m;
node a[N];
bool cmp(node x,node y){
	if(x.x==y.x){
		return x.id<y.id; 
	}
	return x.x>y.x;
}
int p[N];
int ans[M][M];
void solve(){
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			ans[i][j]=0;
		}
	}
	cin>>n>>m;
	bool ftt=0;
	for(int i=1;i<=m;i++){
		int x;
		cin>>x;
		p[i]=x;
		a[i].x=x;
		a[i].id=i;
		if(x>(n+1)/2){
			ftt=1;
		}
	}
	if(ftt){
		cout<<"No"<<endl;
		return ;
	}
	if(n%2==0){
		cout<<"Yes"<<endl;
		for(int i=1;i<=m;i++){
			for(int j=(i&1)+1,cnt=p[i];cnt>0;j+=2,cnt--){
				ans[j][i]=1;
			}
		}
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				cout<<ans[i][j];
			}
			cout<<endl;
		}
		return ;
	}
	sort(a+1,a+m+1,cmp);
	if(a[1].x<(n+1)/2){
		cout<<"Yes"<<endl;
		for(int i=1;i<=m;i++){
			for(int j=(i&1)+1,cnt=p[i];cnt>0;j+=2,cnt--){
				ans[j][i]=1;
			}
		}
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				cout<<ans[j][i];
			}
			cout<<endl;
		}
		return ;
	}
	int pos;
	for(int i=1;i<=m;i++){
		if(a[i].x<(n+1)/2){
			pos=i-1;
			break;
		}
		if(i>=2&&a[i].id-a[i-1].id==1){
			cout<<"No"<<endl;
			return ;
		}
		for(int j=1;j<=n;j+=2){
			ans[j][a[i].id]=1;
		}
	}
	for(int i=a[1].id-1;i>0;i--){
		for(int j=ans[1][i+1]+1,cnt=p[i];cnt>0;j+=2,cnt--){
			ans[j][i]=1;
		}
	}
	for(int i=a[pos].id+1;i<=m;i++){
		for(int j=ans[1][i-1]+1,cnt=p[i];cnt>0;j+=2,cnt--){
			ans[j][i]=1;
		}
	}
	for(int k=2;k<=pos;k++){
		int tmp=a[k].id-a[k-1].id-1;
		if(tmp&1){
			for(int i=a[k-1].id+1;i<a[k].id;i++){
				for(int j=ans[1][i-1]+1,cnt=p[i];cnt>0;j+=2,cnt--){
					ans[j][i]=1;
				}
			}
		}else{
			for(int i=a[k-1].id+1;i<a[k].id;i++){
				int cnt=p[i];
				for(int j=((i-a[k-1].id-1)&1)+1;cnt>0;j+=2){
					if(ans[j][i-1]||ans[j][i+1]){
						break;
					}
					ans[j][i]=1;
					cnt--;
				}
				for(int j=n-((i-a[k-1].id)&1);cnt>0;j-=2){
					if(ans[j][i-1]||ans[j][i+1]){
						cout<<"No"<<endl;
						return ;
					}
					ans[j][i]=1;
					cnt--;
				}
			}
		}
	}
	cout<<"Yes"<<endl;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cout<<ans[i][j];
		}
		cout<<endl;
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int T=1;
	while(T--){
		solve();
	}
	return 0;
}
```
