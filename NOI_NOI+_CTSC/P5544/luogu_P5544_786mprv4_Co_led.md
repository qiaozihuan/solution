# [P5544 [JSOI2016] 炸弹攻击1](https://www.luogu.com.cn/problem/P5544) 题解
## 题目大意
捕获关键词 `一枚`，就是在二维平面上找一个能击败最多敌人的点。
## 大致思路
### 1 引入模拟退火
看到找最值，第一个想到的必然就是~~骗分大师~~模拟退火了。

模拟退火用于在原点进行随机偏移找答案。
### 2 查找
接下来我们要判断在图上某个点放置炸弹能炸到的敌人的最大值。

我们先找最大爆炸半径：炸弹距离楼中心的距离减去楼的半径。

接下来只需要遍历每个敌人是否能被炸到即可。
### 3 防止最差解
~~由于某位 hack 大神的努力~~模拟退火初始点有可能距离敌人比较远，导致答案是 $0$。

我们只需要预处理一下炸弹在敌人位置上的答案，并取最大值即可避免上述情况。

**思路结束，开写代码。**
## AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
double dist(double x1,double yy,double x2,double y2){
    return sqrt((x1-x2)*(x1-x2)+(yy-y2)*(yy-y2));//勾股定理 
}
int n,m,R,sx,sy,x1[15],yy[15],r[1050],x2[1050],y2[1050],ans,now;
double ed=1e-4,D=0.999412,d=10,eps=1e-14;
int calc(int x,int y){//求在(x,y)放置炸弹最多能炸到的敌人数 
    double minr=R;
    for(int i=1;i<=n;i++){
        minr=min(minr,dist(x,y,x1[i],yy[i])-r[i]);//题目限制不能炸到楼，判断最大半径 
    }
    if(minr<eps) return 0;//半径为 0 
    int res=0;
    for(int i=1;i<=m;i++){
        res+=(dist(x,y,x2[i],y2[i])<=minr);//判断在最大半径内能炸到的敌人数量 
    }
    return res;
}
int main(){
    cin>>n>>m>>R;
    for(int i=1;i<=n;i++){
        cin>>x1[i]>>yy[i]>>r[i];
    }
    for(int i=1;i<=m;i++){
        cin>>x2[i]>>y2[i];
    }
    for(int i=1;i<=m;i++){
        int cnt=calc(x2[i],y2[i]);
        if(cnt>ans) ans=cnt,sx=x2[i],sy=y2[i];//预处理能炸到最多敌人的 敌人所在的位置（可以保证不是最差解） 
    }
    while(clock()<CLOCKS_PER_SEC*0.9){//模拟退火 
        int now=calc(sx,sy); 
        for(double T=1e7;T>eps;T*=D){
            double p=sx+(rand()%(2*int(d/T)+1)-int(d/T)),q=sy+(rand()%(2*int(d/T)+1)-int(d/T));//进行偏移 
            int cnt=calc(p,q); 
            if(rand()<exp((cnt-now)/T)*RAND_MAX)
			    sx=p,sy=q,ans=max(ans,now=cnt);
            if(clock()>CLOCKS_PER_SEC*0.9) break;
        }
    }
    cout<<ans;
    return 0;
}
```
