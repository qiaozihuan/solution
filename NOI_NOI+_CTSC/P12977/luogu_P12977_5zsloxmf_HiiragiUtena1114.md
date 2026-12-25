详细揭秘如何用 $O(n\log n)$ 通过这题。

我们可以把条件拆分，回文串这个条件相当于我们跑一遍 Manacher，然后对于每一个中心点有一个长度区间满足以这个点为中心长度在这个范围内。

接下来考虑怎么判断 `?` 的个数超过一半。有一个经典的转化是把 `?` 换成 1，其他字符换成 -1，那么 `?` 超过一半就相当于这段区间和为 0。用树状数组离线统计。

现在考虑计算答案。因为这是一个回文串，所以答案可以在这个串的中心统计，那么只需要记录有几个坐标点和他们后面有几个 `?`，再减去中间点的信息就可以了。

因为这个思路是 $O(n\log n)$ 的，所以不能直接全局 long long，要判断数据大小。特别提醒：这题中 $n^3$ 是会爆 long long 的，作者考试的时候就是因为这个只得了 80 分。

代码如下:
```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 5000010
int n,s[N],le[N*2],ri[N*2],suf[N];
__int128 ans;
char ch[N],t[N*2];
pair<int,int>p[N];
pair<long long,long long>c[N];
tuple<int,int,int,int>ask[N*2];
int lowbit(int x){return x&(-x);}
void add(int x,int k,int v) {
    for (;x<=n;x+=lowbit(x)) {
        c[x].first+=k;
        c[x].second+=v;
    }
}
pair<long long,long long> query(int x) {
    if (x<=0){return {0,0};}
    pair<long long,long long> s={0,0};
    for (;x;x-=lowbit(x)) {
        s.first+=c[x].first;
        s.second+=c[x].second;
    }
    return s;
}
void write(__int128 x) {
    if (x==0){cout<<0;return;}
    vector<int>v;
    while (x){v.push_back(x%10);x/=10;}
    reverse(v.begin(),v.end());
    for (auto y:v){cout<<y;}
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n;
    for (int i=1;i<=n;i++) {
        cin>>ch[i];
        s[i]=s[i-1]+((ch[i]=='?')?1:-1);
        p[i]={s[i-1],i};
    }
    for (int i=n;i>=1;i--) {suf[i]=suf[i+1]+((ch[i]=='?')?1:0);}
    t[0]='$';
    for (int i=1;i<=n;i++) {
        t[i*2-1]=ch[i];
        t[i*2]='#';
    }
    t[n*2]='&';
    int r=0,mid=0;
    for (int i=1;i<n*2;i++) {
        if (i>r) {
            mid=i;
            le[i]=i;
            ri[i]=i;
            while ((le[i]>1)&&(ri[i]<2*n)&&(t[le[i]-1]==t[ri[i]+1])){le[i]--,ri[i]++;}
            r=ri[i];
        }
        else {
            le[i]=mid*2-le[mid*2-i];
            ri[i]=mid*2-ri[mid*2-i];
            if (le[i]>ri[i]) {swap(le[i],ri[i]);}
            le[i]=max(le[i],mid*2-r);
            ri[i]=min(ri[i],r);
            le[i]=max(le[i],i-(ri[i]-i));
            ri[i]=min(ri[i],i+(i-le[i]));
            while ((le[i]>1)&&(ri[i]<2*n)&&(t[le[i]-1]==t[ri[i]+1])){le[i]--,ri[i]++;}
            if (ri[i]>r) {
                mid=i;
                r=ri[i];
            }
        }
    }
    for (int i=1;i<n*2;i++) {
        if (i&1) {
            int x=le[i],y=ri[i],pos=i;
            if (x&1){x=(x+1)/2;}
            else{x=x/2+1;}
            if (y&1){y=(y+1)/2;}
            else{y=y/2;}
            pos=(pos+1)/2;
            int nd=s[pos];
            bool opt=0;
            if (ch[pos]=='?'){nd--;opt=1;}
            ask[i]=make_tuple(nd,x,pos,opt);
        }
        else {
            int x=le[i],y=ri[i];
            if (x&1){x=(x+1)/2;}
            else{x=x/2+1;}
            if (y&1){y=(y+1)/2;}
            else{y=y/2;}
            if (x>y){ask[i]=make_tuple(-n-1,-n-1,-n-1,-n-1);continue;}
            int nd=s[(x+y)/2];
            ask[i]=make_tuple(nd,x,(x+y)/2,2);
        }
    }
    sort(p+1,p+n+1);
    sort(ask+1,ask+2*n);
    int tot=1;
    for (int i=1;i<=n;i++) {
        while ((tot<2*n)&&(p[i].first>(get<0>(ask[tot])))) {
            if (get<0>(ask[tot])==-n-1){tot++;continue;}
            if ((get<1>(ask[tot]))>(get<2>(ask[tot]))){tot++;continue;}
            int mid=get<2>(ask[tot]);
            pair<long long,long long>pr=query(get<2>(ask[tot])),pp=query(get<1>(ask[tot])-1);
            pr.first-=pp.first;
            pr.second-=pp.second;
            pr.second-=pr.first*suf[mid+1];
            int tim;
            if (get<3>(ask[tot])<=1){tim=mid*2;}
            else{tim=mid*2+1;}
            ans+=(__int128)pr.second*tim;
            if (get<3>(ask[tot])==1){ans-=(__int128)pr.first*mid;}
            tot++;
        }
        add(p[i].second,1,suf[p[i].second]);
    }
    while (tot<2*n){
        if (get<0>(ask[tot])==-n-1){tot++;continue;}
        if ((get<1>(ask[tot]))>(get<2>(ask[tot]))){tot++;continue;}
        int mid=get<2>(ask[tot]);
        pair<long long,long long>pr=query(get<2>(ask[tot])),pp=query(get<1>(ask[tot])-1);
        pr.first-=pp.first;
        pr.second-=pp.second;
        pr.second-=pr.first*suf[mid+1];
        int tim;
        if (get<3>(ask[tot])<=1){tim=mid*2;}
        else{tim=mid*2+1;}
        ans+=(__int128)pr.second*tim;
        if (get<3>(ask[tot])==1){ans-=(__int128)pr.first*mid;}
        tot++;
    }
    write(ans);
    return 0;
}
```
