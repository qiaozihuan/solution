# P4697 [CEOI2011] Balloons 题解

[**原题链接**](https://www.luogu.com.cn/problem/P4697)

推荐跳转至[我的博客](https://www.luogu.com.cn/blog/Liu-Tianze/p4697-solution)进行阅读。

### 题目分析

对于每个气球，有两个限制：

- 不能超过半径最大限制 $r_i$ ；

- 与之前的所有气球只能相切，不能重合。

设每一个确定的气球半径为 $ans_i$ ，显然 $ans_1=r_1$ 。

**考虑如何判断两气球相切的情况**，设当前圆的半径为 $R$ ，考虑到第 $i$ 个圆时，作图如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/3zwm71mc.png)

由勾股定理，对于图中绿色三角形，可列出关于 $R$ 的方程：


$(x_i-x_{i-1})^2+(ans_{i-1}-R)^2=(ans_{i-1}+R)^2$

解得 $R= \dfrac{(x_i-x_{i-1})^2}{4\times ans_{i-1}}$

但如果对于每一个圆都计算与之前所有圆相切时的半径，再取最小值的做法，时间复杂度为 $O(n^2)$ ，显然不行。

通过观察发现，考虑第 $i$ 个圆时（图中蓝色和绿色圆），若 $ans_{i-2}<ans_{i-1}$ ，气球 $i$ 的大小**不会受到气球 $i-2$ 的影响。**

![](https://cdn.luogu.com.cn/upload/image_hosting/asumnjho.png)

所以考虑在过程中使用**单调栈**维护之前可能对当前的气球半径有影响的气球编号。

若考虑 $i$ 气球时 $ans_{i-1}<ans_{i}$ ，则将 $i-1$ 弹出。

### 代码实现

实现难度不大，注意何时需要弹出元素即可。

```cpp
#include <iostream>
#include <stack>
using namespace std;
const int N=2e5+10;
double x[N],r[N];
double ans[N];
stack<int> sta;
int main(){
    int n;
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>x[i]>>r[i];
        ans[i]=r[i];
    }
    ans[1]=r[1];
    sta.push(1);
    for(int i=2;i<=n;i++){
        while(!sta.empty()){
            int j=sta.top();
            ans[i]=min(ans[i],(x[i]-x[j])*(x[i]-x[j])*1.0/(4.0*ans[j])*1.0);
            if(ans[i]<ans[j]){
                break;
            }else{
                sta.pop();
            }
        }
        sta.push(i);
    }
    for(int i=1;i<=n;i++){
        printf("%lf\n",ans[i]*1.0);
    }
    return 0;
}

```

算法时间复杂度为 $O(n)$ ，可以通过本题。
