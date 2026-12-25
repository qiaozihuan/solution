好神啊，这个题，太厉害了。

使用单调队列优化多重背包。

对原序列分块，设块长为 $B$。

我们处理 $f_{i,j,x}$ 代表处理丢掉 $[i,j]$ 块，$x$ 元能获得的最大收益。

预处理先枚举 $i$，然后去扫一遍序列，对每一个 $j$ 求出 $f$，时间复杂度是 $O(\frac n B \times nm)$ 的，即 $O(\frac{n^2m}{B})$。

我们假设查询的 $[l,r]$ 的 $\text{belong}$ 分别为 $b_l$ 和 $b_r$。那么我们先得到 $f_{b_l,b_r}$ 的数组作为初始答案，然后再加上散块即可。时间复杂度是 $O(Q \times Bm)$ 的。

平衡时间复杂度，有 $\frac{n^2m}{B}=Q \times Bm$，则 $B=\sqrt{\frac{n^2}{Q}}$。

令 $n,Q$ 同阶，则 $B=\sqrt n$，时间复杂度平衡为 $nm \sqrt n$。

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=1005,M=50,Mod=1e8+7;
int f[M][M][N],now[N];
int c[N],v[N],t[N],n,m,Q;
int belong[N],st[M],ed[M];
int q[N],tmp[N],head=1,tail=0;
/*
c v t 是单价，收益，数量
belong st ed 是分块的信息
q head tail 是单调队列，tmp 记录 dp[x]-x/w[i]*v[i]
f[i][j][x] 代表不看 [i,j] 块 x 元的最大收益，now 是当前在 dp 的数组
*/

inline int read(){
	int s=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s*f;
}

inline void add(int id){//单调队列优化多重背包
    int cost=c[id],val=v[id],num=t[id];
    for(int i=0;i<cost;i++){//枚举余数
        head=1,tail=0;
        for(int tx=0;tx<=(m-i)/cost;tx++){//枚举当前点有几个 val
            tmp[tx]=now[i+tx*cost]-tx*val;
            while(head<=tail && tx-q[head]>num) head++;//删掉超出可选择数量的数
            while(head<=tail && tmp[q[tail]]<=tmp[tx]) tail--;//将队尾更劣的删掉
            q[++tail]=tx;
            now[i+tx*cost]=tmp[q[head]]+tx*val;//转移，注意需要映射会原来的下标
        }
    }
}

signed main(){
    int T;cin>>T;
    while(T--){
        cin>>n>>m>>Q;
        for(int i=1;i<=n;i++) c[i]=read();
        for(int i=1;i<=n;i++) v[i]=read();
        for(int i=1;i<=n;i++) t[i]=read();
        int block=(int)sqrt(n),num=n/block+1;
        for(int i=1;i<=n;i++){
            belong[i]=i/block+1;ed[belong[i]]=i;
            if(st[belong[i]]==0) st[belong[i]]=i;
        }
        //预处理 f 数组
        for(int i=0;i<=num;i++){
            for(int j=1;j<=m;j++) now[j]=0;
            for(int j=1;j<st[i];j++) add(j);//将 [1,i-1] 块的信息放入
            for(int j=1;j<=m;j++) f[i][num][j]=now[j];//从当前块到结尾全部删掉
            for(int j=n;j>ed[i];j--){
                add(j);//将后面的信息放入
                if(st[belong[j]]==j) for(int k=1;k<=m;k++) f[i][belong[j]-1][k]=now[k];//当前是一个块的起点，说明又放了一个块，我们将信息填入 f
            }
        }
        //询问先放整块，再将散块加入
        int last=0;
        while(Q--){
            int l=(read()+last-1)%n+1,r=(read()+last-1)%n+1;if(l>r) swap(l,r);
            if(belong[l]==belong[r]){//散块直接暴力
                for(int i=0;i<=m;i++) now[i]=0;
                for(int i=1;i<l;i++) add(i);
                for(int i=r+1;i<=n;i++) add(i);
            }else{//初始答案为 f[belong[l]][belong[r]]，再加入散块信息
                for(int i=0;i<=m;i++) now[i]=f[belong[l]][belong[r]][i];
                for(int i=st[belong[l]];i<l;i++) add(i);
                for(int i=r+1;i<=ed[belong[r]];i++) add(i);
            }
            //查询最大愉悦度之和与异或和
            int sum=0,num=0;
            for(int i=1;i<=m;i++) sum=(sum+now[i])%Mod,num^=now[i];
            cout<<sum<<" "<<num<<"\n";last=sum;
        }
        //多测记得清空
        for(int i=0;i<=num;i++)
            for(int j=i;j<=num;j++)
                for(int k=0;k<=m;k++) f[i][j][k]=0;
        for(int i=0;i<=m;i++) now[i]=0;
        for(int i=0;i<=num;i++) st[i]=ed[i]=0;
    }
    return 0;  
}
```
:::
