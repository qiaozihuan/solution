最后五分做不出未能 AK，遗憾。

这个题的 $95$ 分做法是简单的。

::::info[弱化]{open}
首先你考虑只有一个坏掉灯泡的局面怎么做。

对区间 $[1,n]$ 进行一次翻转之后查询 $[1,n]$ 中亮的灯泡个数，如果是 $n-1$ 那么只有坏灯泡是暗的，好灯泡均是亮的，直接二分可以 $9$ 次找出坏灯泡。

而如果进行一次翻转 $[1,n]$ 的操作后有 $n$ 个亮的灯泡，说明坏灯泡此次进行了翻转，由于不会连续两次都翻转，所以**下一次坏灯泡必定暴露**，沿用上面二分做法即可。
::::

回到本题，你同样讨论对 $[1,n]$ 翻转一次后有多少个灯泡不亮。

1. 两个灯泡不亮。则考虑直接二分找出这两个灯泡。考虑你本次二分查找 $[l,mid]$ 中有多少个坏灯泡，如果有 $2$ 个或者 $0$ 个就递归一边。否则说明两个坏灯泡分属 $[l,mid]$ 和 $[mid+1,r]$，在两边同时做『只有一个坏灯泡』时的做法即可。
2. 零个灯泡不亮。再进行一次操作，必然是两个坏灯泡亮，好灯泡均不亮。模仿 $\text{Case\ 1}$ 的做法即可。
3. 只有一个灯泡不亮。首先使用『只有一个坏灯泡』的做法找出这一个坏灯泡的位置 $x$。翻转 $[1,n]$ 之后查询 $[x,x]$ 的状态是亮还是不亮，然后就可以直接二分找出第二个不亮的灯泡了。

::::warning[最坏操作次数]{open}

$\text{Case 1}：2+9+9=20$

$\text{Case 2}：2+1+9+9=21$

$\text{Case 3}：2+9+2+9=22$
::::

$\text{Case 3}$ 超过限制 $1$ 次，期望得分 $95$ 分。

然后最后 $5$ 分怎么做呢。发现上面做法一个比较不牛的地方是我们查了一次 $[x,x]$ 是亮还是不亮的，实际上这是不必要的。我们只需要考虑如何使得我每次查找到的都是第二个灯泡的信息，与第一个无关呢？由于 $[l,mid]$ 和 $[mid+1,r]$ 两段中必定有一段不包含 $x$，那一段的信息是完全正确的。你直接查询正确段即可。操作次数 $21$ 次。

平心而论是道好题，最后 $5$ 分成功区分了我这种愚蠢选手，为出题人点赞！

```cpp
#include<bits/stdc++.h>
using namespace std;

inline int read(){
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=x*10+c-'0';
        c=getchar();
    }
    return x*f;
}

int query(int l,int r){
    cout<<"2 "<<l<<" "<<r<<endl;
    return read();
}

void solve(int l,int r){
    cout<<"1 "<<l<<" "<<r<<endl;
}

void ZYX(){
    int n=read();
    solve(1,n);
    int cnt=query(1,n);
    if(cnt==n-2){
        int L=1,R=n;
        while(L<R){
            int mid=(L+R)>>1;
            int temp=query(L,mid);
            int len=mid-L+1;
            if(temp==len)L=mid+1;
            else if(temp==len-2)R=mid;
            else{
                int l=L,r=mid;
                while(l<r){
                    int m=(l+r)>>1;
                    if(query(l,m)!=m-l+1)r=m;
                    else l=m+1;
                }
                int x=l;
                l=mid+1,r=R;
                while(l<r){
                    int m=(l+r)>>1;
                    if(query(l,m)!=m-l+1)r=m;
                    else l=m+1;
                }
                int y=l;
                cout<<"3 "<<x<<" "<<y<<endl;
                return;
            }
        }
    }
    else if(cnt==n){
        solve(1,n);
        int L=1,R=n;
        while(L<R){
            int mid=(L+R)>>1;
            int temp=query(L,mid);
            if(temp==0)L=mid+1;
            else if(temp==2)R=mid;
            else{
                int l=L,r=mid;
                while(l<r){
                    int m=(l+r)>>1;
                    if(query(l,m)!=0)r=m;
                    else l=m+1;
                }
                int x=l;
                l=mid+1,r=R;
                while(l<r){
                    int m=(l+r)>>1;
                    if(query(l,m)!=0)r=m;
                    else l=m+1;
                }
                int y=l;
                cout<<"3 "<<x<<" "<<y<<endl;
                return;
            }
        }
    }
    else{
        int l=1,r=n;
        while(l<r){
            int mid=(l+r)>>1;
            if(query(l,mid)!=mid-l+1)r=mid;
            else l=mid+1;
        }
        int x=l,y=0;
        solve(1,n);
        l=1,r=n;
        while(l<r){
            int mid=(l+r)>>1;
            if(l<=x&&x<=mid){
                if(query(mid+1,r)!=0)l=mid+1;
                else r=mid;
            }
            else{
                if(query(l,mid)!=0)r=mid;
                else l=mid+1;
            }
        }
        y=l;
        cout<<"3 "<<x<<" "<<y<<endl;
    }
}

signed main(){
    int T=read();
    while(T--){
        ZYX();
    }
    return 0;
}
```
