### [P3474 [POI2008] KUP-Plot purchase](https://www.luogu.com.cn/problem/P3474 "T2 方格取数（P3474 [POI2008] KUP-Plot purchase）")
先特判不可能合法的点和一定合法的点，然后就只剩下权值在 $[1,k-1]$ 中的点，这时考虑找到一个子矩阵的权值和大于 $k$，则此时一定有解。
- 考虑这个子矩阵的从上到下每一行，如果这一行的权值和大于 $k$，那么答案属于这一行，因为这时的所有点权小于 $k$，所以可以一个一个删使这一行达到合法范围。
- 如果这一行权值小于 $k$，删去这一行后继续往下找。以此类推，直到剩下的矩阵权值和在合法范围中。

具体来说，处理出每一个点能向上扩展的最大高度，然后单调栈找最大矩阵即可，因为权值是正整数，所以这样一定可以扫描到权值和最大的矩阵，找到之后就执行上述操作即可。
```cpp
#include<bits/stdc++.h>
#define int long long
typedef long long ll;
typedef unsigned long long ull;
inline int read(){char ch=getchar();int x=0,f=1;for(;ch<'0'||ch>'9';ch=getchar())if(ch=='-')f=-1;for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<3)+(x<<1)+(ch^48);return x*f;}
const int N=2e3+10;
int n,k,a[N][N],s[N][N],l[N][N],q[N],head,tail,wi[N],sum[N][N];
inline int ask(int i,int j,int x,int y){
    return sum[x][y]-sum[i-1][y]-sum[x][j-1]+sum[i-1][j-1];
}
signed main(){
    // freopen("matrix.in","r",stdin);freopen("matrix.out","w",stdout);
    std::ios::sync_with_stdio(false);std::cin.tie(0);std::cout.tie(0);
    k=read(),n=read();
    for(int i=1;i<=n;++i)for(int j=1;j<=n;++j){
        a[i][j]=read();
        if(a[i][j]>=k&&a[i][j]<=2*k){std::cout<<j<<' '<<i<<' '<<j<<' '<<i<<'\n';exit(0);}
        if(a[i][j]<k){
            l[i][j]=l[i-1][j]+1;
            s[i][j]=1;
        }
    }
    for(int i=1;i<=n;++i){
        for(int j=1;j<=n;++j)
            sum[i][j]=a[i][j]+sum[i][j-1];
        for(int j=1;j<=n;++j)
            sum[i][j]+=sum[i-1][j];
    }
    int res=0;
    int x=0,y=0,w=0,c=0,pd=0;
    for(int i=1;i<=n;++i){
        for(int i=1;i<=n+1;++i)wi[i]=0;
        head=0,tail=0;
        for(int j=1;j<=n+1;++j){
            int p=l[i][j],zc=0;
            while(p<q[tail]){
                zc+=wi[tail];
                x=i,y=j-1;w=i-q[tail--]+1,c=j-zc;
                if(ask(w,c,x,y)>=k){
                    pd=1;
                    res=ask(w,c,x,y);break;
                }
            }
            if(pd)break;
            q[++tail]=p;wi[tail]=zc+1;
        }
        if(pd)break;
    }
    if(res<k){std::cout<<"NIE\n";exit(0);}
    if(res>=k&&res<=k*2){std::cout<<c<<' '<<w<<' '<<y<<' '<<x<<'\n';exit(0);}
    for(int i=w;i<=x;++i){
        if(res>=k&&res<=k*2){std::cout<<c<<' '<<i<<' '<<y<<' '<<x<<'\n';exit(0);}
        int zc=ask(i,c,i,y);
        if(zc>=k){
            for(int j=c;j<=y;++j){
                zc=ask(i,j,i,y);
                if(zc>=k&&zc<=2*k){std::cout<<j<<' '<<i<<' '<<y<<' '<<i<<'\n';exit(0);}
            }
        }
        res-=zc;
    }   

}
```
