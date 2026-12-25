# 正文

## 分析

看完题目，就会有一个及其朴素的贪心：

- 奇偶行的 `01` 交错排列，就类似这样：
  ```
  101010100000
  010101010101
  101010101010
  010101010000
  ```
这种做法看似很正确，但也很好叉。

如果我的测试数据是：
```
4 5
3 1 1 3
```
~~阁下又如何应对呢？~~

显然，这种贪心是有问题的，但却也具有很强的启发意义。

构造手搓一些例子，我们可以很容易的发现，当 $m$ 是偶数时，这种贪心是完全可以解决的。

问题出现在 $m$ 是奇数的情况上。

但是有时候 $m$ 是奇数的情况有时适用我们的贪心方法……

我们在构造的过程中，很容易发现有一些行是固定的，例如 `101010101`，此时 $a_i=\lceil \frac{m}{2}\rceil$。

这种**固定行**的存在干扰了我们的贪心策略。

然而有些**固定行**却不会产生干扰：   
这种情况处在两个**固定行**中间还有奇数行，理由显然，**固定行**本就处于贪心策略的方案中。

所以我们就找到了问题的核心：

**两个固定行中间存在偶数行怎么处理**。

## 思路

事实上，解决**固定行**中间存在偶数行的问题~~需要我们发扬人类智慧……~~

第一种思考：将偶数行转化为好做的奇数行。经时间检验，难做……

第二种思考：从**固定行**两侧同时交替处理。经时间检验，难做……

第三种思考：……

第 $N$ 种思考：直接放弃原本贪心策略，诞生一种新的放置策略。

> 既然不能实现，就摆脱思维的怪圈。

**考虑如果能放都先放在左侧，如果不能放再放在右侧**。

为什么正确？

- 事实上，这种策略通过左侧放置完可以让下一行右侧的可放位置更多，下一行也就有更多的机会成功放置。

总结一下总共出现了四种情况，按这四种情况分讨即可（$m$ 的奇偶性，有无**固定行**，**固定行**中间行数的奇偶性）。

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
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		p[i]=x;
		a[i].x=x;
		a[i].id=i;
		if(x>(m+1)/2){
			ftt=1;
		}
	}
	if(ftt){
		cout<<"-1"<<endl;
		return ;
	}
	if(m%2==0){
		for(int i=1;i<=n;i++){
			for(int j=(i&1)+1,cnt=p[i];cnt>0;j+=2,cnt--){
				ans[i][j]=1;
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
	sort(a+1,a+n+1,cmp);
	if(a[1].x<(m+1)/2){
		for(int i=1;i<=n;i++){
			for(int j=(i&1)+1,cnt=p[i];cnt>0;j+=2,cnt--){
				ans[i][j]=1;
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
	int pos;
	for(int i=1;i<=n;i++){
		if(a[i].x<(m+1)/2){
			pos=i-1;
			break;
		}
		if(i>=2&&a[i].id-a[i-1].id==1){
			cout<<"-1"<<endl;
			return ;
		}
		for(int j=1;j<=m;j+=2){
			ans[a[i].id][j]=1;
		}
	}
	for(int i=a[1].id-1;i>0;i--){
		for(int j=ans[i+1][1]+1,cnt=p[i];cnt>0;j+=2,cnt--){
			ans[i][j]=1;
		}
	}
	for(int i=a[pos].id+1;i<=n;i++){
		for(int j=ans[i-1][1]+1,cnt=p[i];cnt>0;j+=2,cnt--){
			ans[i][j]=1;
		}
	}
	for(int k=2;k<=pos;k++){
		int tmp=a[k].id-a[k-1].id-1;
		if(tmp&1){
			for(int i=a[k-1].id+1;i<a[k].id;i++){
				for(int j=((i-a[k-1].id)&1)+1,cnt=p[i];cnt>0;j+=2,cnt--){
					ans[i][j]=1;
				}
			}
		}else{
			for(int i=a[k-1].id+1;i<a[k].id;i++){
				int cnt=p[i];
				for(int j=((i-a[k-1].id-1)&1)+1;cnt>0;j+=2){
					if(ans[i-1][j]||ans[i+1][j]){
						break;
					}
					ans[i][j]=1;
					cnt--;
				}
				for(int j=m-((i-a[k-1].id)&1);cnt>0;j-=2){
					if(ans[i-1][j]||ans[i+1][j]){
						cout<<"-1"<<endl;
						return ;
					}
					ans[i][j]=1;
					cnt--;
				}
			}
		}
	}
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
