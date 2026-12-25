# 前言

1. 这道题的输出 $x$ 和 $y$ 是反的。

2. dfs 实际思路和别的题解一样，只不过实现方法不同。

3. 前置知识：单调栈求最大子矩阵，二维前缀和。
# 正文

设 $a_{i,j}$ 表示矩阵的第 $i$ 行 $j$ 列。

那么考虑 $a_{i,j}$ 的每种情况,有以下几个结论。

1. 如果 $a_{i,j}>2 \times k$ 这个点**不能**选。

2. 如果 $a_{i,j}\le 2 \times k$ 并且 $a_{i,j} \ge k$ 直接输出，该点为一种方案。

处理矩阵代码：

```cpp
//sum：二维前缀和，以后要用
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			cin>>a[i][j];
			sum[i][j]=sum[i][j-1]+a[i][j];
			if(a[i][j]>=k&&a[i][j]<=2*k){//满足直接输出
				cout<<j<<" "<<i<<" "<<j<<" "<<i;
				return 0;
			}
			if(a[i][j]<k){
				h[i][j]=h[i-1][j]+1;
			}
		}
		for(int j=1;j<=n;j++){
			sum[i][j]+=sum[i-1][j];
		}
	}
```

接着注意到对于一个矩阵的情况与其类似，又有以下3个结论 （设该矩阵元素和为 $ans$）：

3. 如果 $ans \le 2\times k$ 并且 $ans \ge k$ 直接输出，该矩阵为一种方案。

4. 如果 $ans<k$ 该矩阵内无解。

这个时候，我们发现，因为结论1，所以最后选出来的矩阵中的数都必定小于 $2\times k$ ，所以当 $ans>2\times k$ 时，我们缩小矩阵就有：

5. 如果该矩阵的第一列的元素和小于 $2\times k$ ：直接减小。

6. 如果该矩阵的第一列的元素和大于等于 $2\times k$ ：将矩阵的第一列作为接下来要缩小的目标。

又注意到，在这种情况下，我们每次缩小矩阵都**不会超过** $k$。

那么本来大于 $2\times k$ 的矩阵，每次缩小 $k$ 就一定逃不掉 $k$ 到 $2\times k$ 的区间，也就是绝对有解！

缩小矩阵部分的代码实现：

```cpp
//ans 表示矩阵大小（不好意思和说好的不一样）
//xx，yy表示左上角的坐标
//x，y表示右下角的坐标
inline void dfs(int ans,int xx,int yy,int x,int y){
	if(ans>=k&&ans<=2*k){//如果ans符合，直接输出即可
		cout<<yy<<" "<<xx<<" "<<y<<" "<<x;
		exit(0);
	}
	if(ans<k){//无解的情况
		return;
	}
	if(ans>2*k){//缩小矩阵
		int t=summ(xx,y,x,y);//等会会讲
		int tt=t;
		for(int i=x;i>=xx;i--){
			t-=a[i][y];//枚举第一列
			if(t>=k&&t<=2*k){
				cout<<y<<" "<<min(xx,i-1)<<" "<<y<<" "<<max(i-1,xx);
				exit(0);
			}
		}
		if(y>yy){
        //缩小
			dfs(ans-tt,xx,yy,x,y-1);
		}
	}
	return;
}
```

问题来了：

> 怎么开始算答案了？要缩小哪个矩阵？

那么为了不让我们误把有解判断成无解，考虑到上面的矩阵只要大于 $k$ 就保证有解，所以矩阵越大越好。

那么就可以干脆使用最大的子矩阵，根据第1条定理:

> 如果 $a_{i,j}>2\times k$ 这个点**不能**选。

那么就是[经典板子](https://www.luogu.com.cn/problem/P4147)了。

这部分的代码处理：

```cpp

	for(int i=1;i<=n;i++){
		int tot=0;
		for(int j=1;j<=n;j++){
			while(tot&&h[i][st[tot]]>=h[i][j]){
				tot--;
			}
			l[j]=st[tot]+1;
			st[++tot]=j;
		}
		tot=0;
		for(int j=n;j>=1;j--){
			while(tot&&h[i][st[tot]]>=h[i][j]){
				tot--;
			}
			if(!tot){
				r[j]=n+1-1;
			}
			else{
				r[j]=st[tot]-1;
			}
			st[++tot]=j;
			int t=summ(i-h[i][j]+1,l[j],i,r[j]);//等会会讲
			if(ans<t){
              //记录左上角和右下角的坐标
				lx=i-h[i][j]+1,ly=l[j];
				rx=i,ry=r[j];
				ans=t;
			}
		}
	}
	if(ans<k){
		cout<<"NIE"<<endl;
		return 0;
	}
```

最后注意到：

> `int t=summ(i-h[i][j]+1,l[j],i,r[j]);//等会会讲`

这个函数其实就是[二维前缀和模板](https://www.luogu.com.cn/problem/P5542)了

代码实现：

```cpp
inline int summ(int xx,int yy,int x,int y){
	return sum[x][y]-sum[x][yy-1]-sum[xx-1][y]+sum[xx-1][yy-1];
}
```

# 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int lx,ly,rx,ry,ans=0,sum[2015][2015],a[2015][2015],n,k,h[2015][2015],st[2015],l[2015],r[2015];
inline int summ(int xx,int yy,int x,int y){
	return sum[x][y]-sum[x][yy-1]-sum[xx-1][y]+sum[xx-1][yy-1];
}
inline void dfs(int ans,int xx,int yy,int x,int y){
	if(ans>=k&&ans<=2*k){
		cout<<yy<<" "<<xx<<" "<<y<<" "<<x;
		exit(0);
	}
	if(ans<k){
		return;
	}
	if(ans>2*k){
		int t=summ(xx,y,x,y);
		int tt=t;
		for(int i=x;i>=xx;i--){
			t-=a[i][y];
			if(t>=k&&t<=2*k){
				cout<<y<<" "<<min(xx,i-1)<<" "<<y<<" "<<max(i-1,xx);
				exit(0);
			}
		}
		if(y>yy){
			dfs(ans-tt,xx,yy,x,y-1);		
		}
	}
	return;
}
signed main(){
	cin>>k>>n;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			cin>>a[i][j];
			sum[i][j]=sum[i][j-1]+a[i][j];
			if(a[i][j]>=k&&a[i][j]<=2*k){
				cout<<j<<" "<<i<<" "<<j<<" "<<i;
				return 0;
			}
			if(a[i][j]<k){
				h[i][j]=h[i-1][j]+1;
			}
		}
		for(int j=1;j<=n;j++){
			sum[i][j]+=sum[i-1][j];
		}
	}
	for(int i=1;i<=n;i++){
		int tot=0;
		for(int j=1;j<=n;j++){
			while(tot&&h[i][st[tot]]>=h[i][j]){
				tot--;
			}
			l[j]=st[tot]+1;
			st[++tot]=j;
		}
		tot=0;
		for(int j=n;j>=1;j--){
			while(tot&&h[i][st[tot]]>=h[i][j]){
				tot--;
			}
			if(!tot){
				r[j]=n+1-1;
			}
			else{
				r[j]=st[tot]-1;
			}
			st[++tot]=j;
			int t=summ(i-h[i][j]+1,l[j],i,r[j]);
			if(ans<t){
				lx=i-h[i][j]+1,ly=l[j];
				rx=i,ry=r[j];
				ans=t;
			}
		}
	}
	if(ans<k){
		cout<<"NIE"<<endl;
		return 0;
	}
	dfs(ans,lx,ly,rx,ry);
	return 0;
}
```
