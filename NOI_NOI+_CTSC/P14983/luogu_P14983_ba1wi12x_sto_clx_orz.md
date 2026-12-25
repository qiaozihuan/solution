感觉~~至少我的做法~~是好题。  
先推式子,令 $f_{i,j}$ 表示 $i$ 胜过 $j$ 的概率则有 $f_{i,j}=\dfrac{h_i}{h_i+p_i+s_i}\dfrac{s_j}{h_j+p_j+s_j}+\dfrac{p_i}{h_i+p_i+s_i}\dfrac{h_j}{h_j+p_j+s_j}+\dfrac{s_i}{h_i+p_i+s_i}\dfrac{p_j}{h_j+p_j+s_j}$。  
所以 $i$ 平均赢 $j$ 当且仅当 $f_{i,j}>f_{j,i}$。  
你发现这一点也不好维护，考虑继续推式子，尝试把 $f$ 中的 $i,j$ 拆开。  
我们把 $f_{i,j}$ 和 $f_{j,i}$ 同乘 $(h_i+p_i+s_i)(h_j+p_j+s_j)$，则有  
$$
f_{i,j}>f_{j,i}
\\
\Leftrightarrow h_is_j+p_ih_j+s_ip_j>h_ip_j+p_is_j+s_ih_j
\\
\Leftrightarrow h_ip_j+p_is_j+s_ih_j-(h_is_j+p_ih_j+s_ip_j)<0
\\
\Leftrightarrow 2h_ip_j+2p_is_j+2s_ih_j-2h_is_j-2p_ih_j-2s_ip_j+h_ih_j-h_ih_j+p_ip_j-p_ip_j<0
\\
\Leftrightarrow
(h_ih_j+h_ip_j-2h_is_j-p_ih_j-p_ip_j+2p_is_j)-(h_ih_j-h_ip_j+p_ih_j-p_ip_j-2s_ih_j+2s_ip_j)<0
\\
(h_i-p_i)(h_j+p_j-2s_j)-(h_i+p_i-2s_i)(h_j-p_j)<0
\\
$$
容易注意到式子变成了两个分别只与 $i,j$ 有关的向量的叉积 $<0$。  
题目现在转化为了：给出 $n$ 个向量，你需要找出有多少个三元组，使得三个向量依次和前一个向量叉乘 $<0$。  
这也就是有多少个三元组满足不存在一条直线使得三个向量均在直线的同一侧（不包括直线上）。  
简单容斥以下，真难则反，考虑计数不合法向量个数。  
我们考虑计数经典套路。  
给每个无序三元组钦定一个代表元。  
这里我们钦定是以逆时针角度 $\ge\pi$ 的那个角的终边为起点，逆时针按顺序写下的有序三元组为代表元。  
容易发现这个代表元在存在平角时可能有重复，所以先不算有平角的方案。  
那么极角排序一下，双指针一下以当前向量为起点，终点最远在哪里，然后中间随便选两个都是不合法的。  
至于有平角的方案，注意到直接算会在有两个同向向量且另一个向量反向时算重，这个是好计数的，减掉即可。  
然后就做完了，注意实现细节。  
:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

struct cow
{
    __int128_t h,p,s;
    friend __int128_t cross(cow u,cow v)
    {return((u.h-u.p)*(v.h+v.p-2*v.s))-((v.h-v.p)*(u.h+u.p-2*u.s));}
    int get()const
    {
        if(h+p==2*s)
            return h<p;
        return h+p-2*s<0;
    }
    bool operator<(const cow u)const
    {
        if(get()!=u.get())
            return get()<u.get();
        return cross(*this,u)>0;
    }
    bool operator!=(const cow u)const
    {return (*this<u)||(u<*this);}
    bool operator==(const cow u)const
    {return !(*this!=u);}
};

int T,n;
vector<cow>vec,tmp;

signed main()
{
    cin>>T;
    while(T--)
    {
        cin>>n;
        vec.clear();
        tmp.clear();
        int cnt=0;
        for(int i=0;i<n;i++)
        {
            int h,p,s;
            cin>>h>>p>>s;
            if(h==p&&p==s)
                ++cnt;
            else
                vec.push_back({h,p,s});
        }
        n-=cnt;
        if(n==0)
        {
            cout<<"0\n";
            continue;
        }
        sort(vec.begin(),vec.end());
        tmp=vec;
        for(auto x:tmp)
            vec.push_back(x);
        int r=0,R=0,tr=0,ans=0,tot=0;
        cnt=0;
        for(int i=0;i<n;i++)
        {
            r=max(r,i);
            R=max(R,i);
            while(r+1<n&&vec[i]==vec[r+1])
                ++r;
            while(R+1<n&&vec[i]==vec[R+1])
                ++R;
            while(r+1<n+i&&cross(vec[i],vec[r+1])>=0&&vec[i]!=vec[r+1])
                ++r;
            while(R+1<n+i&&cross(vec[i],vec[R+1])>0)
                ++R;
            ans+=(R-i)*(R-i-1)/2;
            tot+=(r-R)*(r-R-1)/2;
            cnt+=r-R;
        }
        if(vec[0]==vec[n-1])
            cout<<"0\n";
        else
            cout<<n*(n-1)*(n-2)/6-ans-cnt*(n-2)/2+tot<<"\n";
    }
}
```
:::
