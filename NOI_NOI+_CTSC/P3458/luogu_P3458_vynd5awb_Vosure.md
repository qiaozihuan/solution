### 题目分析
此题分为 $2$ 种情况，一种是 $x$ 轴方向长；一种是是 $y$ 轴方向长。而又因为矩形的四个点可以同时被点的 $x$ 值和 $y$ 值更新，所以每种情况又要分 $2$ 个可能去算。
### 整体思路
先说结论：把所有点翻到 $x=y$ 一边去是最优的，具体论证可看[隔壁](https://www.luogu.com.cn/article/vv8h5fnz)。

此题在算法上没有难度，输入输出用一般的 ```cin``` 和 ```cout``` 即可过关（~~看了看一楼好像写了个什么快速输入~~），但需要进行深入思考。依靠题意可知进行优化（在几何上可以看成翻页）后被改动的周长就是优化前的点沿 $y$ 方向来到直线的距离和沿 $x$ 方向到直线的距离差，到了这里，连抄代码的都应该能发现，如果 $x=y$，那么被改动的周长就为 $0$！那么，即可证明把所有点翻到 $x=y$ 一边去是最优的。

知道了结论，再依靠结论模拟即可，这一步就简单到不能再简单了。
### 代码区
核心代码：


```cpp
void f(int lf,int rf,int df,int uf){
    long long sum=0;
    for(int i=1;i<=n;i++){
        if(a[i].x>=lf&&a[i].x<=rf&&a[i].y>=df&&a[i].y<=uf){//分类1
        	a[i].v=0;//记录
        	continue;
		}
        if(a[i].y>=lf&&a[i].y<=rf&&a[i].x>=df&&a[i].x<=uf){//分类2
        	a[i].v=1;//记录
        	sum+=a[i].w;
		}
        else return;
    }
    if(sum<ans){
    	ans=sum;
    	for(int i=1;i<=n;i++)out[i]=a[i].v;
	}
}
```


第一种情况（$x \le y$）：


```cpp
l=min(l,a[i].x),r=max(r,a[i].x);
d=min(d,a[i].y),u=max(u,a[i].y);
```
第二种情况（$x > y$）：


```cpp
l=min(l,a[i].y),r=max(r,a[i].y);
d=min(d,a[i].x),u=max(u,a[i].x);
```


所以，您听懂了吗？只需要分情况讨论，相信聪明的读者一定能完成 AC 代码！

接下来就是美丽的完整代码啦，希望各位别直接复制粘贴，~~至少也要听懂了再复制（小声~~。
```cpp
#include<bits/stdc++.h>
using namespace std;
struct point{//结构体启动！！！
    int x,y,w,v;
};
point a[1000001];
int n,l=INT_MAX,r,u,d=INT_MAX,out[1000010];
long long ans=20000000001;
void f(int lf,int rf,int df,int uf){
    long long sum=0;
    for(int i=1;i<=n;i++){
        if(a[i].x>=lf&&a[i].x<=rf&&a[i].y>=df&&a[i].y<=uf){//分类1
        	a[i].v=0;//记录
        	continue;
		}
        if(a[i].y>=lf&&a[i].y<=rf&&a[i].x>=df&&a[i].x<=uf){//分类2
        	a[i].v=1;//记录
        	sum+=a[i].w;
		}
        else return;
    }
    if(sum<ans){
    	ans=sum;
    	for(int i=1;i<=n;i++)out[i]=a[i].v;
	}
}
int main(){
    cin>>n;
    for(int i=1;i<=n;i++){
        scanf("%d %d %d",&a[i].x,&a[i].y,&a[i].w);
        if(a[i].x<=a[i].y){//情况1
            l=min(l,a[i].x),r=max(r,a[i].x);
            d=min(d,a[i].y),u=max(u,a[i].y);
        }
        else{//情况2
            l=min(l,a[i].y),r=max(r,a[i].y);
            d=min(d,a[i].x),u=max(u,a[i].x);
        }
    }
    cout<<(r-l+u-d)*(long long)(2)<<" ";
    f(l,r,d,u);
    f(d,u,l,r);
    f(l,u,d,r);
    f(d,r,l,u);
    cout<<ans<<endl;
    for(int i=1;i<=n;i++)cout<<out[i];
    return 0;
}
```
