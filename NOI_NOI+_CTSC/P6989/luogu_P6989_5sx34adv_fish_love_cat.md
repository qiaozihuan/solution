nfls.

并没有听懂确定性做法 /yun

但是随机化是比较简单的。

---

考虑固定起点你该怎么打爆 AI。

显然可以把整个 dfa 贺下来，然后从起点开始，依次对应位置派出克制对面的~~宝可梦（大雾）~~，如果赢了就把对面输了的边贺下来指过去，其他的边不要了。

那失败了怎么办？归根结底是这个图最开始起点选的有问题。

这样，我们把图复制成若干层，fail 边在下面的图里随便指一个点即可，这样每次换图都会走一个独立随机的 fail 边，会有 $\frac1n$ 的概率恰好命中。至于原始的信息就可以直接扔掉，把对面的操作当成黑盒即可。

注意到图可以分割成 $500$ 层，也就是说最坏情况下出错概率为 $\left(\frac{99}{100}\right)^{500}$，大概是千分之六这样子。

输最多就输 $499$ 次，$99\%$ 的胜率轻而易举。

注意输出格式。

```cpp
#include<bits/stdc++.h>
using namespace std;
char c[]={'R','P','S'};
struct fish{
    char c;
    int r,p,s;
}a[50005],b[105];
int main(){
    srand(time(0));
    int n;
    cin>>n;
    for(int i=1;i<=n;i++){
        char op;
        int r,p,s;
        cin>>op>>r>>p>>s;
        b[i]={op,r,p,s};
        if(op=='R'){
            a[i].c='P';
            a[i].r=p;
            a[i].p=a[i].s=-1;
        }
        if(op=='P'){
            a[i].c='S';
            a[i].p=s;
            a[i].r=a[i].s=-1;
        }
        if(op=='S'){
            a[i].c='R';
            a[i].s=r;
            a[i].p=a[i].r=-1;
        }
    }
    for(int j=1;j<500;j++)
    for(int i=1;i<=n;i++){
        a[i+j*n]=a[i];
        if(a[i+j*n].s==-1)a[i+j*n].s=rand()%n+1+((j+1)%500)*n;
        else a[i+j*n].s+=j*n;
        if(a[i+j*n].r==-1)a[i+j*n].r=rand()%n+1+((j+1)%500)*n;
        else a[i+j*n].r+=j*n;
        if(a[i+j*n].p==-1)a[i+j*n].p=rand()%n+1+((j+1)%500)*n;
        else a[i+j*n].p+=j*n;
    }
    for(int i=1;i<=n;i++){
        if(a[i].s==-1)a[i].s=rand()%n+1+n;
        if(a[i].r==-1)a[i].r=rand()%n+1+n;
        if(a[i].p==-1)a[i].p=rand()%n+1+n;
    }
    cout<<500*n<<'\n';
    for(int i=1;i<=500*n;i++)
    cout<<a[i].c<<' '<<a[i].r<<' '<<a[i].p<<' '<<a[i].s<<'\n';
    return 0;
}
//         ！有人输就有人赢，凭什么爆仓的总是我？
//       ！！有人输就有人赢，凭什么爆仓的总是我？？
//     ！！！有人输就有人赢，凭什么爆仓的总是我？？？
//   ！！！！有人输就有人赢，凭什么爆仓的总是我？？？？
// ！！！！！有人输就有人赢，凭什么爆仓的总是我？？？？？
```

过不了可以多交几次（
