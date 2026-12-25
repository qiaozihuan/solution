# P1298题解
一开始想的是二分，但不会写，所以用了一种类似的办法：**分数逼近法**。

约定下述变量皆为正数。

### 引理：若 $\frac{a}{b} < \frac{x}{y}$，则 $\frac{a}{b} < \frac{a+x}{b+y} < \frac{x}{y}$。

证明：
$$\because \frac{a}{b}<\frac{x}{y}$$
$$\therefore ay<bx$$
$$\therefore ay+ab<bx+ab$$
$$\therefore a(b+y)<b(a+x)$$
$$\therefore \frac{a}{b} < \frac{a+x}{b+y}$$
类似的，有
$$\frac{x}{y}>\frac{a+x}{b+y}$$
证毕。

根据这个引理，可以考虑用分子之和比上分母之和去逼近原来的小数，其实这类似于二分，只是划分区间的方式不同。

### 关于判断 `TOO MANY`：

可以每次记录目前的分数与原数的差，若有另外的数使差相等，则让 `flag` 等于 $1$。如果找到了更小的差，则更新差，并让 `flag` 等于 $0$。

### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
double r,k; //题中小数，差
int a,b,x,y;//引理中的字母
int ans1,ans2=1;//答案的分子分母
bool flag;
int main(){
    cin>>n>>m>>r;
    a=y=0,b=x=1,k=r;//初始化
    while(true){
	if(a+x>n || b+y>m) break;//越界
	if(abs(1.0*(a+x)/(b+y)-r)==k) flag=1;//差相等
	if(abs(1.0*(a+x)/(b+y)-r)<k){//更小的差
	    k=fabs(1.0000*(a+x)/(b+y)-r);//更新差
	    ans1=a+x,ans2=b+y,flag=0;//更新答案，flag
	    if(k==0) break;//差为0直接跳出
	}
	if(1.0*(a+x)/(b+y)<r) a+=x,b+=y;
	else x+=a,y+=b;//修改a,b,x,y
    }
    if(flag) printf("TOO MANY");//判断
    else printf("%d/%d",ans1,ans2);
    return 0;
}

```
