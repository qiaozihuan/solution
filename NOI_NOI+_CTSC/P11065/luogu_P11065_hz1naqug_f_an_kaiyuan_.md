$%应要求给代码加折叠框$
不难发现任意两个点的高度差不超过 $n+m$。  
从大到小枚举高度 $i$，每次在每个高度大于 $i$ 的点建立补给站，开一个并查集维护点之间是否联通，每层高度都存一下每个点属于哪个联通块。  
把 $h_{i,j} - h_{x,y} + p_{i,j} \geq \lvert i - x\rvert + \lvert j - y\rvert$ 变型一下:  
$$p_{i,j}-(\lvert i - x\rvert + \lvert j - y\rvert+ h_{x,y}-h_{i,j}) \geq 0$$  
设 $ans_{x,y}$ 为最大的 $p_{i,j}-(\lvert i - x\rvert + \lvert j - y\rvert+ h_{x,y}-h_{i,j})$ 如果一个点 $(x_1,y_1)$ 和 另一个点 $(x_2,y_2)$ 属于一个联通块，那么 $ans_{x1,y1}\geq h_{x1,y1}-h_{x2,y2}$。  
$ans$ 的维护从每个高度等于 $i$ 的点 bfs 即可。  
求答案时二分找到最大的 $o$ 使得 $(a,b),(c,d)$ 在一个联通块里。 
时间复杂度 $O(nm(n+m)+q\log (n+m))$ 足以通过本题。  
::::info[ACcode:]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=307;
int mi,T,n,m,i,j,k,ans[N*2][N][N],h[N][N],p[N][N],t[2*N],p2[N*N][2],cut,as[N][N],xa[4]={0,1,0,-1},ya[4]={1,0,-1,0},i1,i2;
int fa[N][N];
int chr(int a)
{
    if(fa[a/N][a%N]==a)
    {
        return a;
    }
    else
    {
        fa[a/N][a%N]=chr(fa[a/N][a%N]);
        return fa[a/N][a%N];
    }
}
bool ji(int a,int b)
{
    return chr(a)==chr(b);   
}
int bing(int a,int b)
{
    if(!ji(a,b)) fa[chr(a)/N][chr(a)%N]=fa[chr(b)/N][chr(b)%N];
    return 0;
}
struct st
{
    int x,y,q;
}s;
queue<st> q;
int rf(int a,int b,int c,int d)
{
    int l=0,r=2*N,mid,as=-1-mi;
    for(;r>=l;)
    {
        mid=l+(r-l)/2;
        if(ans[mid][a][b]==ans[mid][c][d])
        {
            as=mid;
            l=mid+1;
        }
        else r=mid-1;
    }
    return as;
}
int main()
{
 //   freopen("sb.in","r",stdin);
    cin>>n>>m>>T;
    for(i=0;i<n;i++) for(j=0;j<m;j++) cin>>h[i][j];
    for(i=0;i<n;i++) for(j=0;j<m;j++) cin>>p[i][j];
    mi=1145144444;
    for(i=0;i<n;i++) for(j=0;j<m;j++) mi=min(mi,h[i][j]);
    for(i=0;i<n;i++) for(j=0;j<m;j++) h[i][j]-=mi;
    for(i=0;i<N;i++) for(j=0;j<N;j++) fa[i][j]=i*N+j;
    for(i=0;i<N*2;i++) t[i]=-1;
    for(i=0;i<n;i++)
    {
        for(j=0;j<m;j++)
        {
            p2[cut][0]=i*N+j;
            p2[cut][1]=t[h[i][j]];
            t[h[i][j]]=cut++;
        }
    }
    for(i=0;i<N;i++) for(j=0;j<N;j++) as[i][j]=-1;
    for(i=2*N-1;i>=0;i--)
    {
        for(j=t[i];j!=-1;j=p2[j][1])
        {
            if(as[p2[j][0]/N][p2[j][0]%N]<p[p2[j][0]/N][p2[j][0]%N])
            {
                as[p2[j][0]/N][p2[j][0]%N]=p[p2[j][0]/N][p2[j][0]%N];
                for(i1=p2[j][0]/N+1;i1<n;i1++)
                {
                    if(as[i1-1][p2[j][0]%N]-1-h[i1][p2[j][0]%N]+h[i1-1][p2[j][0]%N]>=0) bing(i1*N+p2[j][0]%N,i1*N+p2[j][0]%N-N);
                    if(as[i1][p2[j][0]%N]>=as[i1-1][p2[j][0]%N]-1-h[i1][p2[j][0]%N]+h[i1-1][p2[j][0]%N]) break;
                    else
                    {
                        as[i1][p2[j][0]%N]=as[i1-1][p2[j][0]%N]-1-h[i1][p2[j][0]%N]+h[i1-1][p2[j][0]%N];
                        for(i2=p2[j][0]%N+1;i2<m;i2++)
                        {
                            if(as[i1][i2-1]-1-h[i1][i2]+h[i1][i2-1]>=0) bing(i1*N+i2,i1*N+i2-1);
                            if(as[i1][i2]>=as[i1][i2-1]-1-h[i1][i2]+h[i1][i2-1]) break;
                            else as[i1][i2]=as[i1][i2-1]-1-h[i1][i2]+h[i1][i2-1];
                        }
                        for(i2=p2[j][0]%N-1;i2>=0;i2--)
                        {
                            if(as[i1][i2+1]-1-h[i1][i2]+h[i1][i2+1]>=0) bing(i1*N+i2,i1*N+i2+1);
                            if(as[i1][i2]>=as[i1][i2+1]-1-h[i1][i2]+h[i1][i2+1]) break;
                            else as[i1][i2]=as[i1][i2+1]-1-h[i1][i2]+h[i1][i2+1];
                        } 
                    }
                }
                for(i1=p2[j][0]/N-1;i1>=0;i1--)
                {
                    if(as[i1+1][p2[j][0]%N]-1-h[i1][p2[j][0]%N]+h[i1+1][p2[j][0]%N]>=0) bing(i1*N+p2[j][0]%N,i1*N+p2[j][0]%N+N);;
                    if(as[i1][p2[j][0]%N]>=as[i1+1][p2[j][0]%N]-1-h[i1][p2[j][0]%N]+h[i1+1][p2[j][0]%N]) break;
                    else
                    {
                        as[i1][p2[j][0]%N]=as[i1+1][p2[j][0]%N]-1-h[i1][p2[j][0]%N]+h[i1+1][p2[j][0]%N];
                        for(i2=p2[j][0]%N+1;i2<m;i2++)
                        {
                            if(as[i1][i2-1]-1-h[i1][i2]+h[i1][i2-1]>=0) bing(i1*N+i2,i1*N+i2-1);
                            if(as[i1][i2]>=as[i1][i2-1]-1-h[i1][i2]+h[i1][i2-1]) break;
                            else as[i1][i2]=as[i1][i2-1]-1-h[i1][i2]+h[i1][i2-1];
                        }
                        for(i2=p2[j][0]%N-1;i2>=0;i2--)
                        {
                            if(as[i1][i2+1]-1-h[i1][i2]+h[i1][i2+1]>=0) bing(i1*N+i2,i1*N+i2+1);
                            if(as[i1][i2]>=as[i1][i2+1]-1-h[i1][i2]+h[i1][i2+1]) break;
                            else as[i1][i2]=as[i1][i2+1]-1-h[i1][i2]+h[i1][i2+1];
                        }                      
                    }
                }
                for(i2=p2[j][0]%N+1;i2<m;i2++)
                {
                    if(as[p2[j][0]/N][i2-1]-1-h[p2[j][0]/N][i2]+h[p2[j][0]/N][i2-1]>=0) bing(p2[j][0]/N*N+i2,p2[j][0]/N*N+i2-1);
                    if(as[p2[j][0]/N][i2]>=as[p2[j][0]/N][i2-1]-1-h[p2[j][0]/N][i2]+h[p2[j][0]/N][i2-1]) break;
                    else as[p2[j][0]/N][i2]=as[p2[j][0]/N][i2-1]-1-h[p2[j][0]/N][i2]+h[p2[j][0]/N][i2-1];
                }
                for(i2=p2[j][0]%N-1;i2>=0;i2--)
                {
                    if(as[p2[j][0]/N][i2+1]-1-h[p2[j][0]/N][i2]+h[p2[j][0]/N][i2+1]>=0) bing(p2[j][0]/N*N+i2,p2[j][0]/N*N+i2+1);
                    if(as[p2[j][0]/N][i2]>=as[p2[j][0]/N][i2+1]-1-h[p2[j][0]/N][i2]+h[p2[j][0]/N][i2+1]) break;
                    else as[p2[j][0]/N][i2]=as[p2[j][0]/N][i2+1]-1-h[p2[j][0]/N][i2]+h[p2[j][0]/N][i2+1];
                }  
            }
        }
        for(j=0;j<n;j++)
        {
            for(i1=0;i1<m;i1++)
            {
                ans[i][j][i1]=chr(j*N+i1);
            } 
        }
    }
    for(;T>0;T--)
    {
        int a,b,c,d;
        cin>>a>>b>>c>>d;
        a--;b--;c--;d--;
        cout<<rf(a,b,c,d)+mi<<"\n";
    }
}
```
::::
