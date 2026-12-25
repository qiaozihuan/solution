[题目传送门](https://www.luogu.com.cn/problem/P2603)
### 前言  
本文是一位初中生写的，话是以初中生的口吻写的，希望各位能以简单的角度理解。
## 题目大意
给定一个点列，求出一个点列在另一个点列中与之相似的子点列个数。  
## 题目解法
我们发现这个相似很难办啊，与之能够通过等比例放缩，对称，旋转，平移得到的的图形就称为相似。  
上过初中的会发现，把一个点和与之相连的两条边单独拆开，再把两边相连的两个点连起来，就得到了一个三角形，与之相似的点列则是**一堆相似三角形**拼起来的。  
我们发现，相似三角形的判定条件需要一个角和两条边或两个角，或三个边。但是第二种和第三种方法需要开根，不准（但我不知道出题人卡没卡），所以采用第一种。  
但是，那个角不好表示，我们如果用三角函数的话，是不准的（~~而且求三角函数也要求第三边啊~~），故用向量求解。  
这里的知识就超纲了，向量的**点积**和**叉积**正好可以表示，且两边的长宽之比要**平方后通分**。  
做一个形象的比喻，相似三角形是字符，则前面的几个串是模式串，最后一个串是…这样就是一个 ACAM 了。  
你也肯定注意到了，字符集很大，所以**后缀数组**直接**暴力**即可，否则会炸空间。**不要**开除点积叉积之外 `long long` 也否则会炸空间，记得用**要**在 `int*int` 时开 `long long` 并乘 `1LL` 否则会炸空间
::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

//#define int long long

const int N=100005,L=2000005;

int n,m,len,s[L],sa[L],rk[L],ork[L],buc[L],id[L],ht[L];

bool cmp(int a,int b,int w)
{
    return ork[a]==ork[b]&&ork[a+w]==ork[b+w];
}

void build(int sz)// 跟别的 ACAM 差不多
{
    int mx=N-1;
    int p=0;
    
    for(int i=1;i<=sz;i++)
    {
        buc[rk[i]=s[i]]++;
    }
    for(int i=1;i<=mx;i++)
    {
        buc[i]+=buc[i-1];
    }
    for(int i=sz;i>=1;i--)
    {
        sa[buc[rk[i]]--]=i;
    }
    
    for(int w=1;;w<<=1)
    {
        p=0;
        for(int i=sz-w+1;i<=sz;i++)
        {
            id[++p]=i;
        }
        for(int i=1;i<=sz;i++)
        {
            if(sa[i]>w)
            {
                id[++p]=sa[i]-w;
            }
        }
        
        memset(buc,0,sizeof(buc));
        memcpy(ork,rk,sizeof(rk));
        p=0;
        
        for(int i=1;i<=sz;i++)
        {
            buc[rk[i]]++;
        }
        for(int i=1;i<=mx;i++)
        {
            buc[i]+=buc[i-1];
        }
        for(int i=sz;i>=1;i--)
        {
            sa[buc[rk[id[i]]]--]=id[i];
        }
        p=0;
        for(int i=1;i<=sz;i++)
        {
            rk[sa[i]]=cmp(sa[i-1],sa[i],w)?p:++p;
        }
        mx=p;
        if(p==sz)
        {
            break;
        }
    }
    
    for(int i=1,k=0;i<=sz;i++)
    {
        if(k)
        {
            k--;
        }
        while(s[i+k]==s[sa[rk[i]-1]+k])
        {
            k++;
        }
        ht[rk[i]]=k;
    }
}

//表示相似三角形的特征
struct dat
{
    int a,b;        // 两条边的长度的平方（归一化后）
    long long c,d;  // c:叉积的平方，d:点积的平方（归一化后）
    
    // 计算两个向量的特征
    void cal(pair<int,int> x,pair<int,int> y)
    {
        int x1=x.first;
        int y1=x.second;
        int x2=y.first;
        int y2=y.second;
        
        // 计算向量长度的平方
        a=x1*x1+y1*y1;
        b=x2*x2+y2*y2;  // 向量长度的平方
        
        // 计算叉积和点积
        c=x1*y2-y1*x2;
        d=x1*x2+y1*y2;
        
        // 平方以消除符号影响
        c*=abs(c);
        d*=abs(d);
        
        // 归一化处理
        long long g=__gcd(1LL*a*b,abs(c));
        c/=g;
        g=__gcd(1LL*a*b,abs(d));
        d/=g;
        int t=__gcd(a,b);
        a/=t;
        b/=t;
    }
    
    bool operator<(const dat &oth) const
    {
        if(a!=oth.a) return a<oth.a;
        if(b!=oth.b) return b<oth.b;
        if(c!=oth.c) return c<oth.c;
        return d<oth.d;
    }
    
    bool operator==(const dat &oth) const
    {
        return a==oth.a&&b==oth.b&&c==oth.c&&d==oth.d;
    }
}d[L];  //特征值

int cnt,fa[L],val[L],pos[N],ans[N],sym[N];
vector<dat> seq[N];

int find(int x)
{
    return fa[x]==x?x:fa[x]=find(fa[x]);
}

void merge(int x,int y)
{
    x=find(x),y=find(y);
    if(x!=y)
    {
        val[x]+=val[y];
        fa[y]=x;
    }
}

signed main()
{
    cin>>n>>m;
    for(int i=1;i<=m+1;i++)
    {
        int k;
        if(i<=m)
        {
            cin>>k;
        }
        else
        {
            k=n;
        }
        vector<pair<int,int>> pt;
        int x,y;
        cin>>x>>y;
        for(int j=1;j<k;j++)
        {
            int nx,ny;
            cin>>nx>>ny;
            pt.push_back({nx-x,ny-y});
            x=nx;
            y=ny;
        }
        // 特判：如果点列只有两个点
        if(k==2&&i<=m)
        {
            ans[i]=n-1;  // 任何长度为2的点列都相似
            continue;
        }
        // 计算正向和反向的特征值序列，处理对称
        vector<dat> v1,v2;
        for(int j=1;j<pt.size();j++)
        {
            dat tmp;
            tmp.cal(pt[j-1],pt[j]);
            v1.push_back(d[++cnt]=tmp);
        }
        // 计算反向的特征值（处理对称相似）
        for(auto &it:pt)
        {
            it.first=-it.first;
        }
        for(int j=1;j<pt.size();j++)
        {
            dat tmp;
            tmp.cal(pt[j-1],pt[j]);
            v2.push_back(tmp);
        }
        seq[i]=v1;
        sym[i]=v1==v2;  // 记录是否自对称
        
        // 如果是目标点列，还需要保存反向序列
        if(i==m+1)
        {
            for(auto it:v2)
            {
                d[++cnt]=it;
            }
            seq[i+1]=v2;  // 额外存储反向序列
        }
    }
    // 降低字符集大小
    sort(d+1,d+cnt+1);
    cnt=unique(d+1,d+cnt+1)-d-1;
    // 将所有特征值序列拼接成一个大字符串
    for(int i=1;i<=m+2;i++)  // m+2是因为包含了目标的正向和反向
    {
        pos[i]=len+1;  // 记录每个序列的起始位置
        for(auto it:seq[i])
        {
            s[++len]=lower_bound(d+1,d+cnt+1,it)-d;
        }
        s[++len]=cnt+i;  // 添加分隔符（每个序列使用不同的分隔符）
    }
    build(len);
    int p[L],q[N];
    for(int i=1;i<=m;i++)
    {
        q[i]=i;
    }
    for(int i=1;i<=len;i++)
    {
        val[i]=sa[i]>=pos[m+1];
        fa[i]=p[i]=i;
    }
    // 按高度从大到小排序（用于从长到短合并）
    sort(p+1,p+len+1,[&](int x,int y){return ht[x]>ht[y];});
    // 按查询长度从大到小排序
    sort(q+1,q+m+1,[&](int x,int y){return seq[x].size()>seq[y].size();});
    int now1=1,now2=1;
    for(int i=N-1;i>=1;i--)
    {
        while(now1<=len&&ht[p[now1]]==i)
        {
            merge(p[now1],p[now1]-1);
            now1++;
        }
        while(now2<=m&&seq[q[now2]].size()==i)
        {
            ans[q[now2]]=val[find(rk[pos[q[now2]]])];
            now2++;
        }
    }
    // 如果是自对称的需要除以2
    for(int i=1;i<=m;i++)
    {
        cout<<ans[i]/(sym[i]?2:1)<<"\n";
    }
    return 0;
}
``````
::::
