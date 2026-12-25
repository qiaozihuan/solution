[题目传送门](https://www.luogu.com.cn/problem/P5193)。

几乎是曼哈顿距离转切比雪夫距离板子。

## 思路

对于两个点 $(x_1,y_1),(x_2,y_2)$，其曼哈顿距离为 $|x_1-x_2|+|y_1-y_2|$，切比雪夫距离为 $\max(|x_1-x_2|,|y_1-y_2|)$。

若将原坐标系上的两点改成 $(x_1+y_1,x_1-y_1),(x_2+y_2,x_2-y_2)$，那么新坐标系上的切比雪夫距离就是原系上的曼哈顿距离，代入即可得证。

同理，若将原坐标系上的两点改成 $(\frac{x_1+y_1}{2},\frac{x_1-y_1}{2}),(\frac{x_2+y_2}{2},\frac{x_2-y_2}{2})$，那么新坐标系上的曼哈顿距离就是原系上的切比雪夫距离。

本题将曼哈顿距离转成切比雪夫距离，那么现在我们只需对新坐标系上的点考虑 $\max(|x_1-x_2|,|y_1-y_2|)\le R$，将点按横坐标排序，双指针维护当前满足 $x_j\ge x_i-R$ 的最小 $j$，用 `multiset` 维护点区间 $[j,i]$ 的纵坐标，找到两个点 $k_1,k_2$ 使得 $k_1$ 是 $[j,i]$ 中在 $i$ 点上方且纵坐标离 $i$ 纵坐标最接近的点，$k_2$ 是 $[j,i]$ 中在 $i$ 点下方且纵坐标离 $i$ 纵坐标最接近的点，并将 $i,k_1,k_2$ 合并，可以发现这样合并一定能覆盖该点能影响的所有点。

时间复杂度 $\mathcal O (n\log n)$。


```cpp
#include <bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define mk make_pair
using namespace std;

const int Maxn=1e5+6;
int n,R;
struct node{
    int x,y;
}a[Maxn];
int f[Maxn];
int qfind(int key){
    return key==f[key]?key:f[key]=qfind(f[key]);
}
inline void Merge(int x,int y){
    int qx=qfind(x),qy=qfind(y);
    if(qx==qy) return ;
    f[qy]=qx;
}

multiset<pii >s;

int main(){
    scanf("%d%d",&n,&R);
    for(int i=1;i<=n;i++) f[i]=i;
    for(int i=1;i<=n;i++){
        int x,y;
        scanf("%d%d",&x,&y);
        a[i].x=x+y,a[i].y=x-y;
    }
        
    sort(a+1,a+n+1,[](node x,node y){
        return x.x<y.x;
    });
    int l=1;
    for(int i=1;i<=n;i++){
        while(a[l].x<a[i].x-R) s.extract(mk(a[l].y,l)),l++;
        if(!s.empty()){
            auto it=s.lower_bound(mk(a[i].y,i));
            if(it!=s.end() and abs(it->first - a[i].y)<=R) Merge(it->second,i); 
            if(it!=s.begin()){
                it--;
                if(abs(it->first - a[i].y)<=R) Merge(it->second,i);
            }
        }
        
        s.insert(mk(a[i].y,i));
    }
    int ans=0;
    for(int i=1;i<=n;i++) if(qfind(i)==i) ans++;
    printf("%d\n",ans);

    system("pause");
    return 0;
}
```
