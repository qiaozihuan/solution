# 题解思路

这个题，由于棋子可以重叠的缘故，不难想到行和列是相互独立的。不妨分开来看，那么问题就从二维的变成了两个一维的合成。

不妨仅仅考虑列坐标，也就是说，在一条横轴上 $1 \sim n$ 这 $n$ 个坐标点上，都放置了一枚棋子。

先考虑怎么查询第 $k$ 个棋子的位置，不妨先记录下其初始位置 $pos_k$，又记 $[L, R]$ 是全体棋子位置的"紧实的"左右边界。

那么，由于移动棋子的操作是所有棋子一起移动。因此，我们不妨把左移所有棋子操作看做把棋盘的左边界 $L$ 往右推动，而把右移所有棋子操作看做把棋盘的右边界 $R$ 往左推动。当然，这样一来 $[L, R]$ 和棋子实际所处区间显然是存在偏差的，可以用一个变量 $\Delta$ 来记录这个偏差。

这样一来，由于 $L$ 只能右移，$R$ 只能左移。也就是说，一颗棋子一旦碰到过边界，就不会再离开边界。因此，我们根据初始位置 $pos_k$，以及目前全体棋子的左右边界 $[L, R]$ 就能判断第 $k$ 枚棋子是否处在边界。当然，我们知道 $[L, R]$ 一旦被往里推动一段距离之后（即 $1 < L \le R < n$），一定范围内的左右移动棋子是不会使得 $[L, R]$ 变小的，这个时候只需要调整一下 $\Delta$ 即可。

接下来，要考虑怎么查询有多少对棋子处在同一个格子内。这个时候不妨重新考虑二维原问题，也就是说现在有上下左右四条边界往里压棋子。那么很显然的，棋子的重叠只可能发生在左上、右上、左下、右下四个角上，且棋子一旦重叠就再也不可能分开。

所以，我们只需要用 $cUL, cUR, cDL, cDR$ 分别维护撞到过左上角、右上角、左下角、右下角的棋子数目即可，并且控制所有棋子只会被计数一次。

这样一来，只需要特判一下所有棋子被压成一行或一列甚至一格的情况，剩下来直接求 $C_{cUL}^2 + C_{cUR}^2 + C_{cDL}^2 + C_{cDR}^2$ 即可。


```cpp
#include<cstdio>
     
    #define N 300001
     
    int n;
     
    int a[N],b[N];
     
    long long C[N];
    int lu,ld,ru,rd;
     
    bool vis[N];
     
    void cal(int );
     
    struct node
    {
        int l,r,d;
        
        int pos[N],id[N]; 
        
        void initial()
        {
            l=1; 
            r=n;
            d=0;
        }
        
        void initial2()
        {
            cal(id[1]);
            cal(id[n]);
        }
        
        void add(int p,int i)
        {
            pos[i]=p;
            id[p]=i;
        }
        
        void movel(int k)
        {
            while(l<r && l+d-k<1) cal(id[++l]);    
            if(l+d-k>=1) d-=k;
            else d=1-l;
        }
        
        void mover(int k)
        {
            while(l<r && r+d+k>n) cal(id[--r]);
            if(r+d+k<=n) d+=k;
            else d=n-r;
        }
        
        int getpos(int x)
        {
            if(x<=l) return l+d;
            else if(x>=r) return r+d;
            else return x+d;
        }
        
    }lr,ud;
     
    void cal(int x)
    {
        if(vis[x]) return;
        if(lr.pos[x]<=lr.l && ud.pos[x]<=ud.l) 
        {
            vis[x]=true;
            lu++;
        }
        else if(lr.pos[x]<=lr.l && ud.pos[x]>=ud.r)
        {
            vis[x]=true;
            ld++;
        }
        else if(lr.pos[x]>=lr.r && ud.pos[x]<=ud.l)
        {
            vis[x]=true;
            ru++;
        }
        else if(lr.pos[x]>=lr.r && ud.pos[x]>=ud.r)
        {
            vis[x]=true;
            rd++;
        }
    }
     
    long long solve()
    {
        if(lr.l==lr.r && ud.l==ud.r) return C[lu+ld+ru+rd];
        if(lr.l==lr.r) return C[lu+ru]+C[ld+rd];
        if(ud.l==ud.r) return C[lu+ld]+C[ru+rd];
        return C[lu]+C[ru]+C[ld]+C[rd]; 
    }
     
    int main()
    {
        int T,m,x,y;
        char s[3];
        for(int i=1;i<N;++i) C[i]=1ll*(i-1)*i/2;
        scanf("%d",&T);
        while(T--)
        {
            scanf("%d%d",&n,&m);
            lr.initial();
            ud.initial();
            lu=ld=ru=rd=0;
            for(int i=1;i<=n;++i) vis[i]=0;
            for(int i=1;i<=n;++i)
            {
                scanf("%d%d",&a[i],&b[i]);
                lr.add(b[i],i);
                ud.add(a[i],i);
            }
            lr.initial2();
            ud.initial2();
            while(m--)
            {
                scanf("%s",s);
                if(s[0]=='!') printf("%lld\n",solve());
                else
                {
                    scanf("%d",&x);
                    if(s[0]=='L') lr.movel(x);
                    else if(s[0]=='R') lr.mover(x);
                    else if(s[0]=='U') ud.movel(x);
                    else if(s[0]=='D') ud.mover(x);
                    else printf("%d %d\n",ud.getpos(a[x]),lr.getpos(b[x]));
                }
            }
        }
    }
```
