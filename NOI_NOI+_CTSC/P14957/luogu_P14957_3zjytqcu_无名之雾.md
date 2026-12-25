你说得对但是我比 KDT 常数更小。

## solution

比较奇异搞笑的做法，大家当看个乐子。

对于第一维，我们将所有的矩形和询问都按照 $x_1$ 坐标排序。跑一个扫描线，对于每一个询问，问题转化为动态插入点 $(y_1, x_2, y_2)$ 并查询区域计数。

然后对于第二维，我们直接值域分块。我们将 $y_1$ 的值域进行离散化，并分成 $B_1$ 个块。插入的时候定期重构，查询的时候对于询问 $y_1 \le Y_{j,1}$ 整块直接查 $x_2 \ge X_{j,2} \land y_2 \ge Y_{j,2}$，散块暴力即可。

对于第三第四维，我们在一个块内按照 $x_2$ 排序，将排好的序列再分块，分成 $B_2$ 个块，对于每个小块，预处理一个按照 $y_2$ 排序的数列。

查询的时候在 $x_2$ 序列上二分查找一个 $X_{j,2}$，确定一个后缀，散块暴力查，整块在预处理的 $y_2$ 数组上二分查 $Y_{j,2}$ 即可。


单次查询复杂度是：

$$\frac{N}{B_1} + B_1 \cdot \left( \frac{N}{B_1 B_2} + B_2 \log N \right)$$

令 $B_1=B_2=(N/ \log N)^{1/3}$ 得到一个 $O(M\times N^{2/3} \log^{1/3} N)$ 的做法。

也就是 $O(N^{5/3} \log^{1/3} N)$ 理论上比 4DT 优秀，但是比 3DT 和 2DT 劣。

实际上跑的飞快，随便调一下块长就过了。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
// #define int long long
inline int read(){
    int s=0,w=1;
    char c=getchar();
    while(c<'0'||c>'9'){if(c=='-')w=-1;c=getchar();}
    while(c>='0'&&c<='9')s=s*10+c-'0',c=getchar();
    return s*w;
}
inline void out(int x){
    if(x==0){putchar('0');return;}
    int len=0,k1=x,c[10005];
    if(k1<0)k1=-k1,putchar('-');
    while(k1)c[len++]=k1%10+'0',k1/=10;
    while(len--)putchar(c[len]);
}
const int N=4e5+5,SZ=3277;
struct R{int x1,y1,x2,y2,id;}r[N],q[N];
struct P{int y1,x2,y2;};
int ans[N],Y[N],yy,vis[N/SZ+5];
struct B{
    vector<P>v;vector<vector<int>>s;int sz,ms;
    void add(int y1,int x2,int y2){v.push_back({y1,x2,y2});}
    void build(){
        if(v.empty())return;
        sort(v.begin(),v.end(),[&](P a,P b){return a.x2<b.x2;});
        sz=v.size();ms=min(sz,200);int cnt=(sz+ms-1)/ms;s.assign(cnt,{});
        for(int i=0;i<cnt;i++){
            for(int j=i*ms;j<min((i+1)*ms,sz);j++)s[i].push_back(v[j].y2);
            sort(s[i].begin(),s[i].end());
        }
    }int qry(int x2,int y2,int y1,bool f){
        if(v.empty())return 0;
        if(f){int c=0;for(auto&p:v)if(p.y1<=y1&&p.x2>=x2&&p.y2>=y2)c++;return c;}
        auto it=lower_bound(v.begin(),v.end(),x2,[&](P a,int v){return a.x2<v;});
        if(it==v.end())return 0;int i=it-v.begin(),k=i/ms,c=0,nb=s.size();
        for(int j=i;j<min((k+1)*ms,sz);j++)if(v[j].y2>=y2)c++;
        for(int j=k+1;j<nb;j++)c+=s[j].end()-lower_bound(s[j].begin(),s[j].end(),y2);
        return c;
    }
}bl[N/SZ+5];
vector<P>buf;
void flush(){
    if(buf.empty())return;vector<int>d;
    for(auto&p:buf){
        int k=(upper_bound(Y,Y+yy,p.y1)-Y-1)/SZ;
        if(!vis[k])vis[k]=1,d.push_back(k);
        bl[k].add(p.y1,p.x2,p.y2);
    }for(int k:d)bl[k].build(),vis[k]=0;buf.clear();
}signed main(){
    int n=read(),m=read(),p=0;
    for(int i=0;i<n;i++)r[i]={read(),read(),read(),read(),i},Y[yy++]=r[i].y1;
    sort(Y,Y+yy);yy=unique(Y,Y+yy)-Y;
    for(int i=0;i<m;i++)q[i]={read(),read(),read(),read(),i};
    sort(r,r+n,[&](R a,R b){return a.x1<b.x1;});
    sort(q,q+m,[&](R a,R b){return a.x1<b.x1;});
    for(int i=0;i<m;i++){int cnt=0;
        while(p<n&&r[p].x1<=q[i].x1){
            buf.push_back({r[p].y1,r[p].x2,r[p].y2});p++;
            if(buf.size()>SZ)flush();
        }for(auto&x:buf)if(x.y1<=q[i].y1&&x.x2>=q[i].x2&&x.y2>=q[i].y2)cnt++;
        int idx=upper_bound(Y,Y+yy,q[i].y1)-Y-1;
        if(idx>=0){
            int k=idx/SZ;
            for(int j=0;j<k;j++)cnt+=bl[j].qry(q[i].x2,q[i].y2,0,0);
            cnt+=bl[k].qry(q[i].x2,q[i].y2,q[i].y1,1);
        }ans[q[i].id]=cnt;
    }for(int i=0;i<m;i++)cout<<ans[i]<<"\n";
    return 0;
}
```
:::
