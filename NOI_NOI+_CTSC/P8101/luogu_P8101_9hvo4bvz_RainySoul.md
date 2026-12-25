### 前置知识：闵可夫斯基和

> 摘自 OI-wiki：点集 $P$ 和点集 $Q$ 的闵可夫斯基和 $P+Q$ 定义为 $P+Q=\{a+b|a\in P,b\in Q\}$。即把点集 $Q$ 中的每个点看做一个向量，将点集 $P$ 中每个点沿这些向量平移，最终得到的结果的集合就是点集 $P+Q$。

很厉害的性质：

两个凸包的闵可夫斯基和的凸包可以由它们的边极角排序之后顺次连接得到。

于是你可以 $O(n \log n)$ 实现两个凸包的合并。

### 回归本题

考虑把所有可达的点的集合画出来，首先单独看一组向量：

![](https://cdn.luogu.com.cn/upload/image_hosting/fixv2h8n.png)

显然答案一定在 $A,B,C$ 三点的凸包上，接下来我们直接将这一组向量的凸包拿出来考虑。

![](https://cdn.luogu.com.cn/upload/image_hosting/vbrbwbq7.png)

然后加入第二组向量：

![](https://cdn.luogu.com.cn/upload/image_hosting/h9bkhw83.png)

就是将第一组向量的凸包沿第二组向量平移：

![](https://cdn.luogu.com.cn/upload/image_hosting/pan8pocm.png)

不难发现此时答案也一定在这个新图形的凸包的某个顶点上，如果你选出的点不在凸包的顶点上调整一下是不劣的。

![](https://cdn.luogu.com.cn/upload/image_hosting/06xi0e9x.png)

原来的平移前的凸包需要擦除。

然后就变成【模板】闵可夫斯基和 了，对于组向量跑出凸包，然后使用闵可夫斯基和合并凸包。

由于任意两个凸包合并之后的边集是不变的，你可以直接将所有凸包上的边都拎下来之后极角排序。输出时的起始点是每组选出 $y$ 最大且在此基础上 $x$ 最小的点将坐标加起来。

```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
const int N=200010;
const double pi=acos(-1);
inline int read(){
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=x*10+c-'0';
        c=getchar();
    }
    return x*f;
}
int T,n,flag[N],startx,starty;
struct zyx{int x,y;double tan;}a[N];
bool cmp(zyx a,zyx b){return a.x<b.x||(a.x==b.x&&a.y<b.y);}
bool cmp1(zyx a,zyx b){return a.y>b.y||(a.y==b.y&&a.x<b.x);};
bool cmp2(zyx a,zyx b){return a.tan<b.tan;}
vector<zyx> ans;
void sol(){
    n=read();
    for(int i=1;i<=n;i++)a[i].x=read(),a[i].y=read();
    sort(a+1,a+1+n,cmp);
    vector<int> v;
    v.clear();
    for(int i=1;i<=n;i++){
        int nx=a[i].x,ny=a[i].y;
        while(1){
            if((int)v.size()<=1)break;
            int xf=a[v[v.size()-2]].x,yf=a[v[v.size()-2]].y;
            int xs=a[v.back()].x,ys=a[v.back()].y;
            if((ny-ys)*(xs-xf)<(ys-yf)*(nx-xs))v.pop_back();
            else break;
        }
        v.push_back(i);
    }
    for(int i=0;i<=n;i++)flag[i]=0;
    for(int i=1;i<(int)v.size();i++)flag[v[i]]=1;
    for(int i=n-1;i>=1;i--){
        if(flag[i])continue;
        int nx=a[i].x,ny=a[i].y;
        while(1){
            if((int)v.size()<=1)break;
            int xf=a[v[v.size()-2]].x,yf=a[v[v.size()-2]].y;
            int xs=a[v.back()].x,ys=a[v.back()].y;
            if((ny-ys)*(xs-xf)<(ys-yf)*(nx-xs))v.pop_back();
            else break;
        }
        v.push_back(i);
    }
    for(int i=0;i<(int)v.size()-1;i++)
        ans.push_back((zyx){a[v[i+1]].x-a[v[i]].x,a[v[i+1]].y-a[v[i]].y,0});
    sort(a+1,a+1+n,cmp1);
    startx+=a[1].x,starty+=a[1].y;
}
void minkowski(){
    for(int i=0;i<(int)ans.size();i++)
        ans[i].tan=atan2(ans[i].y,ans[i].x);
    sort(ans.begin(),ans.end(),cmp2);
    int x=startx,y=starty,res=0;
    for(int i=0;i<(int)ans.size();i++){
        x+=ans[i].x,y+=ans[i].y;
        res=max(res,x*x+y*y);
    }
    cout<<res;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    T=read();
    while(T--)sol();
    minkowski();
    return 0;
}
```

致谢：感谢神~~人~~ [Larryyu](https://www.luogu.com.cn/user/475329) 帮助我指出思路错误。大家快来[私信](https://www.bilibili.com/opus/663165636562649094)膜他吧！
