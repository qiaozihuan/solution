## 前言

赛时拼尽全力无法战胜，不过一发没提交，没掉等级分。

~~首先强制钦定[奶龙](/user/750292)和[暴暴龙](/user/750771)打的不分上下。~~

这里提供两个做法，一个是正确的，另一个有一部分没有完成，有做出来的可以告诉我。

## 题目分析

判断显然的一些无解比较简单：$n\ne m$、数的个数不同。

**下面只考虑 $n=m$，且各个数出现次数都相同的情况。**

注意到 $q_{\max}=n$，考虑一个个拼。

我们只需要把 $a$ 数组一点一点按照 $b$ 拼好就行。

相同的数不是很好处理，不妨搞成不同的数，不会影响答案。

### 方法一（可行性未知，还是建议看看）

首先把 $b_1$ 在 $a$ 中对应的数放到 $a_1$。

枚举 $i$，每次把 $b_i$ 在其中所对应的数放到 $a_i$。

上面两种操作可以使用区间 $[pos,pos+1]$，只会有一次出现 $pos=n$。

这时候我们使用了 $n-2$ 次（一共 $1\sim n-1$，最后一次没处理）。这时如果 $n=3$ 不一定有解，需要分类讨论。否则我们可以借助前面的一大段来移动，可以在 $2$ 次内解决。总共不超过 $n$。

数据结构需要支持：插入、删除、查询 $v$ 的出现位置。

### 一种可以通过 Subtask 2 的实现方法

这里不是暴力，是接着上面思路的平衡树维护。

部分内容源于[奶龙](/user/750292)的帮助。

考虑用平衡树维护 $(id,val)$，平衡树维护按照 $id$ 排序的序列。容易发现插入删除非常容易——$id$ 取平均数即可。

此时我们再使用一个桶，维护每一个值对应的 `id`，这样可以 $O(1)$ 更新每个数对应的 $id$。

唯一的问题是使用 `__int128` 也只支持较少次数的插入。

这里给一份代码（欢迎完善这个思路）。

```cpp
//#undef _GLIBCXX_HAVE_ICONV
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
/*
#include"ext/pb_ds/assoc_container.hpp"
#include"ext/pb_ds/tree_policy.hpp"*/
using namespace std;
using namespace __gnu_pbds;
constexpr int N=5e4+1;
int T,h,n,m,a[N],b[N],tmp1[N],tmp2[N]/*,lstuse[N],pre[N],nxt[N]*/,vis[N],tot,lst[N];
__int128 box[1+N<<1];
//vector<int>pos[N];
vector<tuple<int,int,int> >vec;
tree<pair<__int128,int>,null_type,less<pair<__int128,int> >,rb_tree_tag,tree_order_statistics_node_update>tr;
vector<int>nval[N];
void Main(){
	tot=0;
    vec.clear(),tr.clear();
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        tmp1[i]=a[i];//pre[i]=(i==1?-1:i-1),nxt[i]=(i==n?-1:i+1);
//        pos[a[i]].push_back(i);
    }
    for(int i=1;i<=m;i++){
        cin>>b[i];
        tmp2[i]=b[i];
    }
    if(n!=m){
        cout<<"-1\n";
        return;
    }
    sort(tmp1+1,tmp1+n+1);
    sort(tmp2+1,tmp2+n+1);
    for(int i=1;i<=n;i++)
        if(tmp1[i]!=tmp2[i]){/*
            for(int i=1;i<=n;i++)
                pos[a[i]].clear();*/
            cout<<"-1\n";
            return;
        }
    if(n==1){
        cout<<"0\n";
        return;
    }
    if(n==2){
        if(a[1]==b[1]&&a[2]==b[2])
            cout<<"0\n";
        else
            cout<<"-1\n";/*
        for(int i=1;i<=n;i++)
            pos[a[i]].clear();*/
        return;
    }
    if(n==3){
        if(a[1]==b[1]&&a[2]==b[2])
            cout<<"0\n";
        else if(a[1]==b[2]&&a[2]==b[3])
            cout<<"1\n1 2 1\n";
        else if(a[2]==b[1]&&a[3]==b[2])
            cout<<"1\n2 3 0\n";
        else cout<<"-1\n";/*
        for(int i=1;i<=n;i++)
            pos[a[i]].clear();*/
        return;
    }
    for(int i=1;i<=n;i++)
    	if(!vis[a[i]])
    		vis[a[i]]=1,tmp1[i]=a[i];
    	else{
    		tmp1[i]=N+(++tot)-1;
    		nval[a[i]].push_back(tmp1[i]);
		}
    for(int i=1;i<=n;i++)
    	vis[a[i]]=0;
    for(int i=1;i<=n;i++)
    	if(!vis[b[i]])
    		vis[b[i]]=1;
    	else
    		b[i]=nval[b[i]][lst[b[i]]++];
    for(int i=1;i<=n;i++)
    	lst[a[i]]=0,nval[a[i]].clear(),vis[a[i]]=0;
    for(int i=1;i<=n;i++)
    	a[i]=tmp1[i];/*
    for(int i=1;i<=n;i++)
    	cout<<a[i]<<' '<<b[i]<<'\n';*//*
    for(int i=1;i<=n;i++)
        cout<<a[i]<<" \n"[i==n];
    for(int i=1;i<=n;i++)
        cout<<b[i]<<" \n"[i==n];*/
    for(int i=1;i<=n;i++){
        box[a[i]]=__int128(i*N*2)*1000000000000000000ll,
        box[a[i]]*=__int128(10000000000000ll);
        tr.insert({box[a[i]],a[i]});
    }
    for(int i=1;i<=n-2;i++){
    	int p1=tr.order_of_key({box[b[i]],b[i]})+1,p2=p1+1; /*
        int p1=pos[b[i]][lstuse[b[i]]++],
            p2=nxt[p1];*/
//        cout<<i<<' '<<p1<<' '<<p2<<'\n'; 
        if(p2==n+1){
//            nxt[pre[p1]]=-1;
//            vec.push_back(make_tuple(i,n-1,i));
			vec.push_back(make_tuple(i,n-1,i));
            tr.erase(tr.find_by_order(p1-1));
            auto v1=(i==1?make_pair(__int128(0),0ll):(*tr.find_by_order(i-2))),v2=*tr.find_by_order(i-1);
            tr.insert({box[b[i]]=/*(v1.first+v2.first)/2*/v1.first+1,b[i]});/*
            assert(vec.size()==i);
            assert(i<=n-2);*/
            continue;
        }
        vec.push_back(make_tuple(p1,p2,i-1));/*
        pos[a[p2]][lstuse[a[p2]]]=i+1,
        lstuse[a[p2]]++;
        pre[nxt[p2]]=pre[p1],nxt[pre[p1]]=nxt[p2];
        vec.push_back(make_tuple(i-1+p1,i+p1,i-1));*/
        pair<__int128,int>p=*tr.find_by_order(p1),q=*tr.find_by_order(p1-1);
//        cout<<box[b[i]]<<' '<<b[i]<<'\n';
//		cout<<p.first<<' '<<p.second<<'\n';
        tr.erase(p),tr.erase(q);/*
        for(auto it=tr.begin();it!=tr.end();it++)
        	cout<<(it->first)<<' '<<(it->second)<<'\n';*/
        auto v1=(i==1?make_pair(__int128(0),0ll):(*tr.find_by_order(i-2))),v2=*tr.find_by_order(i-1);
        __int128 val=(v1.first+1+v2.first)/2;
        tr.insert({box[q.second]=v1.first+1,q.second}),
        tr.insert({box[p.second]=val*1,p.second});/*
        for(auto it=tr.begin();it!=tr.end();it++)
        	cout<<(it->first)<<' '<<(it->second)<<'\n';
        	cout<<'\n';*//*
        assert(vec.size()==i);
        assert(i<=n-2);*/
    }
//    assert(vec.size()<=n-1);
	int p1=tr.order_of_key({box[b[n-1]],b[n-1]})+1,p2=p1+1;
    if(p2==n+1){
    	vec.push_back(make_tuple(1,n-2,1)),
    	vec.push_back(make_tuple(2,n,0));
    }
//    assert(vec.size()<=n);
	/*
    int x=pos[b[n-2]][lstuse[b[n-2]]++],
        y=pos[b[n-1]][lstuse[b[n-1]]++],
        z=pos[b[n]][lstuse[b[n]]++],p,q,r;
    if(pre[x]==y&&nxt[x]==z)
        p=y,q=x,r=z;
    else if(pre[x]==z&&nxt[x]==y)
        p=z,q=x,r=y;
    else if(pre[y]==x&&nxt[y]==z)
        p=x,q=y,r=z;
    else if(pre[y]==z&&nxt[y]==x)
        p=z,q=y,r=x;
    else if(pre[z]==x&&nxt[z]==y)
        p=x,q=z,r=y;
    else if(pre[z]==y&&nxt[z]==x)
        p=y,q=z,r=x;
    if(p==x&&q==y&&r==z);
    else if(p==z&&q==x&&r==y)
        vec.push_back(make_tuple(n-1,n,n-3));
    else if(p==y&&q==z&&r==x)
        vec.push_back(make_tuple(n-2,n-1,n-2));
    else if(p==x&&q==z&&r==y){
        vec.push_back(make_tuple(1,n-2,1)),
        vec.push_back(make_tuple(2,n,0));
    }
    else if(p==y&&q==x&&r==z){
        vec.push_back(make_tuple(1,n-2,1)),
        vec.push_back(make_tuple(2,n-3,0));
    }
    else if(p==z&&q==y&&r==x){
        vec.push_back(make_tuple(n-3,n-2,n-2)),
        vec.push_back(make_tuple(1,n-2,1)),
        vec.push_back(make_tuple(2,n,0));
    }*/
//    assert(vec.size()<=n);
    cout<<vec.size()<<'\n';
    for(auto tmp:vec){
    	int l=get<0>(tmp),r=get<1>(tmp),k=get<2>(tmp);
        cout<<l<<' '<<r<<' '<<k<<'\n';
	}/*
    for(int i=1;i<=n;i++)
        lstuse[a[i]]=0;*/
    return;
}
signed main(){
    for(cin>>T>>h;T;--T)
        Main();
    return 0;
}
//melo vs lcx!
```

### 方法二——通过了此题的解法

考虑基本不变上面的策略，只是每次合并把 $1\sim (i-1)$ 的连续段整体移动到 $i$ 前。

我们每次记录这个连续段的位置，现在的问题是移动到哪。

这样只需要维护 $i$ 这个位置之前在 $b$ 中出现的也更靠前的数的个数。这样就知道 $1\sim i-1$ 删去之后这个数在哪。这是一个二维偏序问题，可以 CDQ 分治或者树状数组维护。

组成 $1\sim 2$ 的连续段需要分类讨论，次数不超过 $2$，和方法一类似，总次数也不超过 $n$。这里组成之后可以暴力修改 $a$ 序列，因为修改次数是 $O(1)$ 次，不会劣化复杂度。

时间复杂度 $O(T\times n\log n)$。

## 代码

代码是方法二的。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=5e4+1;
int T,h,n,m,a[N],b[N],tmp1[N],tmp2[N],tot,lst[N],pos[N<<1],f[N],val[N],vis[N];
vector<tuple<int,int,int> >vec;
vector<int>nval[N],tmp;
void add(int i,int k){
    #define lowbit(x) ((x)&(-(x)))
    for(;i<N;i+=lowbit(i))
        f[i]+=k;
    return;
    #undef lowbit
}
int qry(int x){
    #define lowbit(x) ((x)&(-(x)))
    int ret=0;
    while(x)
        ret+=f[x],x-=lowbit(x);
    return ret;
    #undef lowbit
}
void Main(){
	tot=0;
    vec.clear();
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        tmp1[i]=a[i];
    }
    for(int i=1;i<=m;i++){
        cin>>b[i];
        tmp2[i]=b[i];
    }
    if(n!=m){
        cout<<"-1\n";
        return;
    }
    sort(tmp1+1,tmp1+n+1);
    sort(tmp2+1,tmp2+n+1);
    for(int i=1;i<=n;i++)
        if(tmp1[i]!=tmp2[i]){
            cout<<"-1\n";
            return;
        }
    if(n==1){
        cout<<"0\n";
        return;
    }
    if(n==2){
        if(a[1]==b[1]&&a[2]==b[2])
            cout<<"0\n";
        else
            cout<<"-1\n";
        return;
    }
    if(n==3){
        if(a[1]==b[1]&&a[2]==b[2])
            cout<<"0\n";
        else if(a[1]==b[2]&&a[2]==b[3])
            cout<<"1\n1 2 1\n";
        else if(a[2]==b[1]&&a[3]==b[2])
            cout<<"1\n2 3 0\n";
        else cout<<"-1\n";
        return;
    }
    for(int i=1;i<=n;i++)
    	if(!vis[a[i]])
    		vis[a[i]]=1,tmp1[i]=a[i];
    	else{
    		tmp1[i]=N+(++tot)-1;
    		nval[a[i]].push_back(tmp1[i]);
		}
    for(int i=1;i<=n;i++)
    	vis[a[i]]=0;
    for(int i=1;i<=n;i++)
    	if(!vis[b[i]])
    		vis[b[i]]=1;
    	else
    		b[i]=nval[b[i]][lst[b[i]]++];
    for(int i=1;i<=n;i++)
    	lst[a[i]]=0,nval[a[i]].clear(),vis[a[i]]=0;
    for(int i=1;i<=n;i++)
    	a[i]=tmp1[i];
    for(int i=1;i<=n;i++)
        pos[a[i]]=i;
    if(pos[b[1]]+1==pos[b[2]]);
    else if(pos[b[2]]+1==pos[b[1]]){
        if(pos[b[2]]>2)
            vec.push_back(make_tuple(1,pos[b[2]],1)),
            vec.push_back(make_tuple(2,pos[b[1]]-1,0));
        else
            vec.push_back(make_tuple(pos[b[1]],n,0)),
            vec.push_back(make_tuple(2,n-1,0));
    }
    else if(pos[b[1]]>pos[b[2]])
        vec.push_back(make_tuple(pos[b[2]]+1,pos[b[1]],pos[b[2]]-1));
    else{
        if(pos[b[1]]!=1)
            vec.push_back(make_tuple(1,pos[b[1]],pos[b[2]]-pos[b[1]]-1));
        else if(pos[b[2]]!=n)
            vec.push_back(make_tuple(pos[b[2]],n,pos[b[1]]));
        else
            vec.push_back(make_tuple(pos[b[1]]+1,pos[b[2]]-1,0));
    }
    for(auto[l,r,k]:vec){
//        cout<<l<<' '<<r<<' '<<k<<'\n';
        tmp.clear();
        for(int i=l;i<=r;i++)
            tmp.push_back(a[i]);
        for(int i=l,j=r+1;j<=n;i++,j++)
            a[i]=a[j];
        for(int i=n-(r-l+1),j=n;i>k;i--,j--)
            a[j]=a[i];
        for(int i=0,j=k+1;i<tmp.size();i++,j++)
            a[j]=tmp[i];
    }
    for(int i=1;i<=n;i++)
        pos[a[i]]=i;
    for(int i=1;i<=n;i++){
        val[pos[b[i]]]=qry(pos[b[i]]);
        add(pos[b[i]],1);
    }
    for(int i=3,p=pos[b[2]];i<=n;i++)
        vec.push_back(make_tuple(p-i+2,p,pos[b[i]]-val[pos[b[i]]]-1)),p=pos[b[i]]-val[pos[b[i]]]-1+i;
    cout<<vec.size()<<'\n';
    for(auto[l,r,k]:vec)
        cout<<l<<' '<<r<<' '<<k<<'\n';
    for(int i=1;i<=n;i++)
        add(pos[b[i]],-1);
    return;
}
signed main(){
    for(cin>>T>>h;T;--T)
        Main();
    return 0;
}
//melo vs lcx!
```
