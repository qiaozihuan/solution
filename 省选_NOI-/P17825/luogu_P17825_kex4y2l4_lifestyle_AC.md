~~前情题外话：本人比较菜，瞅了一眼初版题解，但是感觉初版代码可读性有点差（菜鸡本人并没有看懂），自己按照理解手写了一下过了，遂贴一篇较为人性化的题解，并附上详细解释。~~
### 思路：
初版题解给的思路是递归的形式，我们先想想是怎么想到的。

思考：

- 对于题面的描述，我们就可以发现它和求汉诺塔的移动方式构造比较像，如果类比一下那道题目的求解（也是递归），可以将递归这个思路划入到思考里面。
- 对于一组数在一个堆里，只能剩下两个堆可以供我们移动调整，也就是说最多只能将这些数分为两组，调动一下敏感的思维，对于“二”这个数字我们可以想到二分，而如果类比二分的思想再将两组尽可能快速的排出一个顺序，就是可以按中间编号的箱子为隔点，将小于中间编号的为一组，大于中间编号的为另一组，不断延伸下去，当分完后左右两边都最多剩一个的话，左右两边的箱子便都可以直接放回第一堆，就是分治的思想。

像这样：

![3.png](https://cdn.luogu.com.cn/upload/image_hosting/5e4d1eao.webp)

编号大的放一堆，编号小的放一堆。先放的在下面，后移动的在上面。

- 其次，对于构造，如果以整体来看的话就太复杂了，不如我们将一个大的编号序列拆成小块，将小块的情况解决出来的话，大的就自然而然的出来了。
- 最后一个小点，我们处理小块任务的时候，移动的堆的底下一定会有大块任务的残留，不用管，因为题面说是从最上面搬箱子，所以我们默认底部残留没有就好了。

现在知道了怎么想到的以及大体思路，我们就可以从头到尾理一遍处理过程了。

对于 solve 函数（也就是递归函数），我们发现我们至少要三个变量， $l$ $r$ $from$ ， $l$ $r$ 是我们要知道处理到当前的编号的范围，而 $from$ 则是确定我们这一堆箱子到底在堆编号的哪一堆里面，方便统计答案。

以下便和初版题解代码有所不同 ~~（因为没看懂初版题解的代码）~~

并不明白题解代码是怎么巧妙实现的，所以我们直接使用不动脑子的大分讨方法。

对于箱子移动的方法，给自己定好一个标准就好。

比如我的标准是：

- 如果这堆箱子在第 1 堆上，那么默认小的移到第 2 堆，大的移到第 3 堆。
- 如果这对箱子在第 2 堆上，那么默认小的移到第 1 堆，大的移到第 3 堆。
- 如果这对箱子在第 3 堆上，那么默认小的移到第 1 堆，大的移到第 2 堆。

比较简单粗暴。暴力查找这一堆箱子当前所在堆，记下移动答案，并把当前箱子移动到相应堆就好。

移动完后，因为题面要求编号小的在下，编号大的在上，所以递归编号小的，再递归编号大的。

如果 $l=r$ ，说明只需要处理一个箱子，看看这个箱子在不在第一堆，如果不在，就把他直接移到第一堆，存入答案。**注意这里也要把箱子在堆之间移动，不能只记答案，否则就会扰乱后面处理 ~~（我就是这么错的）~~。**

最后输出答案就好了（这里推荐使用 vector 存储三堆中的箱子编号）。

### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=505;
const int M=260005;
vector<int> a[5];
int n,m;
struct node{
	int x,y;
}ans[M];
int cnt=0;
void solve(int l,int r,int from){
	if(l==r){//只有一个箱子的情况 
		if(from!=1){
			ans[++cnt].x=from;
			ans[cnt].y=1;
			a[1].push_back(a[from][a[from].size()-1]);//别忘将箱子移动！ 
			a[from].pop_back();
		}
		return ;
	}
	int mid=(l+r)/2;//寻找中间编号 
	int len=r-l+1;
	if(from==1){//如果当前在堆1 
		int ll=a[1].size();
		for(int i=ll-1;i>=ll-len;i--){
			if(a[1][i]<=mid){
				ans[++cnt].x=1;
				ans[cnt].y=2;
				a[2].push_back(a[1][i]);
			}
			else{
				ans[++cnt].x=1;
				ans[cnt].y=3;
				a[3].push_back(a[1][i]);
			}
			a[1].pop_back();
		}
		solve(l,mid,2);
		solve(mid+1,r,3);
	}
	else if(from==2){//如果当前在堆2
		int ll=a[2].size();
		for(int i=ll-1;i>=ll-len;i--){
			if(a[2][i]<=mid){
				ans[++cnt].x=2;
				ans[cnt].y=1;
				a[1].push_back(a[2][i]);
			}
			else{
				ans[++cnt].x=2;
				ans[cnt].y=3;
				a[3].push_back(a[2][i]);
			}
			a[2].pop_back();
		}
		solve(l,mid,1);
		solve(mid+1,r,3);
	}
	else{//如果当前在堆3
		int ll=a[3].size();
		for(int i=ll-1;i>=ll-len;i--){
			if(a[3][i]<=mid){
				ans[++cnt].x=3;
				ans[cnt].y=1;
				a[1].push_back(a[3][i]);
			}
			else{
				ans[++cnt].x=3;
				ans[cnt].y=2;
				a[2].push_back(a[3][i]);
			}
			a[3].pop_back();
		}
		solve(l,mid,1);
		solve(mid+1,r,2);
	}
}
int main(){
	scanf("%d %d",&n,&m);
	bool flag=1;
	int shang=0;
	for(int i=1;i<=n;i++){
		int x;
		scanf("%d",&x);
		if(x<shang){//特判一下如果本来就是OK的话就不用整理了 
			flag=0;
		}
		shang=x;
		a[1].push_back(x);
	}
	if(flag){
		printf("0");
		return 0;
	}
	solve(1,n,1);
	printf("%d\n",cnt);
	for(int i=1;i<=cnt;i++){
		printf("%d %d\n",ans[i].x,ans[i].y);
	}
	return 0; 
}
```
~~（虽然代码冗余，但是分讨真的不需要太多脑子呀！）~~

完结撒花。
