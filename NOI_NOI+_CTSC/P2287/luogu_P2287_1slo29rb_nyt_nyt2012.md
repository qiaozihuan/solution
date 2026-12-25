题目就是求三维凸包表面积，说 $n\le100$，$O(n^2)$ 做法可过，考虑增量法。

我们需要知道空间向量的基本计算知识：
1. 表示：我们用坐标 $(x,y,z)$ 表示一个空间向量。
2. 模长：空间向量 $(x,y,z)$ 的模长为空间直角坐标系中原点到点 $(x,y,z)$ 的距离，即 $\sqrt{x^2+y^2+z^2}$。
3. 加减：两个空间向量加减后还是一个空间向量，坐标为两空间向量各维度分别相加减后的值。
4. 点乘：两向量点乘后结果是一个实数，具体的，$\vec v\cdot\vec u=x_v\times x_u+y_v\times y_u+z_v\times z_u$，即两向量各维度乘积之和。
5. 叉乘：$\vec v\times\vec u=(y_v\times z_u-z_v \times y_u,z_v\times x_u-x_v\times z_u,x_v\times y_u,y_v\times x_u)$，可以用它快速算出法向量和三角形面积。
6. 法向量：对于一个平面，其法向量垂直于该平面。

我们可以开始算凸包了。增量法的过程比较简单：我们逐一加入每个点，以此点为点光源，将被照到的面去掉，加入新的面。但这样说很抽象，具体步骤是这样的：对于平面 $S:(A,B,C)$，$A,B,C$ 为三个顶点，如果法向量 $\vec n$ 与 $\vec{AP}$（$P$ 为光源）的点乘值小于 $0$，则该面不可见。

时间复杂度 $O(n^2)$，空间复杂度 $O(n^2)$，可用 `bitset` 优化空间。
::::success[代码]
```cpp
#include<bits/stdc++.h>
#define rnd()rand()*1.0/RAND_MAX*eps*(rand()%2?1:-1)
#define ld long double
using namespace std;
const ld eps=1e-12;
const int maxn=2e3+5;
int n;
struct VEC{//向量
    ld x,y,z;//坐标
    inline VEC operator-(VEC k){//减运算
        return {x-k.x,y-k.y,z-k.z};
    }
    inline VEC operator+(VEC k){//加运算
        return {x+k.x,y+k.y,z+k.z};
    }
    inline VEC operator*(VEC k){//叉乘运算
        return {y*k.z-z*k.y,z*k.x-x*k.z, x*k.y-y*k.x};
    }
    inline ld operator%(VEC k){//点乘运算
        return x*k.x+y*k.y+z*k.z;
    }
    ld length(){//模长
        return sqrt(x*x+y*y+z*z);
    }
}a[maxn];
struct face{//面，只存三角形
    int d[3];//面上三个顶点的编号
    inline VEC normal(){//法向量
        return(a[d[1]]-a[d[0]])*(a[d[2]]-a[d[0]]);
    }
    inline ld area(){//面积
        return normal().length()/2.0;
    }
    inline bool cansee(VEC& x){//可否可见
        return ((x-a[d[0]])%normal())>0;
    }
}s[maxn],t[maxn],g[maxn];
bitset<maxn>vis[maxn];
int main(){
    srand(time(0));
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i].x>>a[i].y>>a[i].z;
        a[i].x+=rnd();a[i].y+=rnd();a[i].z+=rnd();
        //处理四点共面，进行小抖动
    }
    int tot=0;
    s[++tot]={1,2,3};
    s[++tot]={3,2,1};
    for(int i=4;i<=n;i++){//逐一加面
        int tcnt=0;
        for(int j=1;j<=tot;++j){//算每面是否可见
            bool flag=s[j].cansee(a[i]);
            if(flag)g[++tcnt]=s[j];
            for(int k=0;k<3;++k){
                int x=s[j].d[k],y=s[j].d[(k+1)%3];
                vis[x][y]=flag;
            }
        }
        int cnt=0;
        for(int j=1;j<=tot;j++)if(!s[j].cansee(a[i]))t[++cnt]=s[j];
        for(int j=1;j<=tcnt;j++){//加面
            for(int k=0;k<3;k++){
                int x=g[j].d[k],y=g[j].d[(k+1)%3];
                if(!vis[y][x]&&vis[x][y])t[++cnt]={x,y,i};
            }
        }
        tot=cnt;
        for(int j=1;j<=tot;j++)s[j]=t[j];
    }
    ld ans=0;
    for(int i=1;i<=tot;i++)ans+=s[i].area();//计算面积
    printf("%.6Lf\n",ans);
    return 0;
}
```
::::
