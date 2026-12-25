这绝对是这场最难的题目。

首先刻画一下操作次数下界，不妨缩掉所有极大的同色相邻段，不妨默认我们操作中不会把一个串删空，那么当段数变成 $2$ 时就终止了。

显然一次操作至多让段数减少 $2$，故若最开始有 $S$ 段，存在一个下界是 $\lceil \frac{S-2}{2} \rceil$。

考虑能不能取到。

考虑分类一下，先研究 $s,t$ 开头颜色不同的情况。

次时两个串形如 $ababab\dots,bababa\dots$ 我们交换两个串的开头可以给两个串颜色段减 $1$。但是我们一个段被减到长度为 $1$ 时该操作会失效，所以我们希望在第一次操作中将两个串调整为段数相差不超过 $1$（当段数差不超过 $1$ 时最后的情形是 $a,ba$，此时可以利用上取整带来的多一次操作消完）且消去两段。**但是并不是所有初始串**都存在满足这样条件的第一次操作，比如说 $ababab,b$ 和 $abababab,ba$，对于这样的串考虑退而求其次，在第一次操作中将两个串调整为段数相差不超过 $1$ 且不消去段，也就是把长的段的一个前缀直接移给短的段，不难发现对于这样的段我们多了一次操作，接下来说明这是必须的：如果每次都在两个串中消去总共两个段，那么操作后的串依然满足不存在一次消去两个段且将段数调整为差不超过 $1$ 的操作，所以我们必须要一次额外的操作将段数差调整到不超过 $1$。

然后考虑 $s,t$ 开头相同的情况。

一种朴素的想法是额外操作一次转换为开头不同的情况。并在这个过程中让两串段数差尽可能小。

但是这么构造会发现在一些点上多操作了一次，考虑构造一些其他的形式简单的操作：设 $|s|>|t|$，那么我们可以交换 $s$ 的长度为 $2$ 的前缀与 $t$ 长度为 $1$ 的前缀，这么操作会使得 $s$ 段数减少 $2$，$t$ 段数不变，这个操作有效的条件是 $|s|>2,|t|>1$，不难发现这么操作可以让所有初始 $|s|>2,|t|>1$ 的串递归到几种简单的情况，而且可以验证这些简单的情况跑前面朴素的想法可以在满足下界的前提下操作完，因此这么构造是可以直接取到下界的（如果初始 $|s|,|t|$ 都是 $2$ 的倍数，那么不可能在每次减少两段的情况下使得开头段颜色不同，故下界会多一次刚好满足）。

而对于初始有一个段长度为 $1$ 的情况，也可以证明跑前面的朴素想法是最优的。

```cpp
#include<bits/stdc++.h>
using namespace std;
deque< array<int,2> > s,t;
string S,T;
vector< array<int,2> > vec;
int rev;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>S>>T;
    int lst=-1;
    int cnt=0;
    for(char c:S){
        if(c-'a'!=lst){
            if(lst!=-1) s.push_back({lst,cnt});
            lst=c-'a';
            cnt=1;
        }else cnt++;
    }
    s.push_back({lst,cnt});
    lst=-1,cnt=0;
    for(char c:T){
        if(c-'a'!=lst){
            if(lst!=-1) t.push_back({lst,cnt});
            lst=c-'a';
            cnt=1;
        }else cnt++;
    }
    t.push_back({lst,cnt});
    if(s[0][0]==t[0][0]&&s.size()>=2&&t.size()>=2){
        while((s.size()>2||t.size()>2)&&s.size()>1&&t.size()>1){
            if(s.size()<t.size()) swap(s,t),rev^=1;
            array<int,2> fs0=s.front();
            s.pop_front();
            array<int,2> fs1=s.front();
            s.pop_front();
            array<int,2> ft=t.front();
            t.pop_front();
            if(rev==0) vec.push_back({fs0[1]+fs1[1],ft[1]});
            else vec.push_back({ft[1],fs0[1]+fs1[1]});
            t[0][1]+=fs1[1];
            t.push_front(fs0);
            s[0][1]+=ft[1];
        }
    }
    if(s[0][0]==t[0][0]){
        //长的补给短的
        if(s.size()<t.size()){
            swap(s,t);
            rev^=1;
        }
        int ch=0;
        int mi=1e9;
        for(int i=1;i<=(int)s.size();i+=2){
            if(abs((int)s.size()-i-((int)t.size()+i-1))<=mi){
                mi=abs((int)s.size()-i-((int)t.size()+i-1));
                ch=i;
            }
        }
        for(int i=ch;i<=ch;i+=2){
            int sum=0;
            for(int j=0;j<i;j++) sum+=s[j][1];
            if(rev==0) vec.push_back({sum,0});
            else vec.push_back({0,sum});
            for(int j=i-1;j>=0;j--){
                array<int,2> f=s[j];
                if(j==i-1) t[0][1]+=f[1];
                else t.push_front(f);
            }
            for(int j=0;j<i;j++) s.pop_front();
            break;
        }
    }
    if(s.size()<t.size()){
        swap(s,t);
        rev^=1;
    }
    if(abs((int)s.size()-(int)t.size())>1){
        //长的补给短的
        bool flag=false;
        for(int i=1;i<=(int)s.size();i+=2){
            if(abs((int)t.size()-1+i-(t.size()>1)-((int)s.size()-i))<=1){
                int sum=0;
                for(int j=0;j<i;j++) sum+=s[j][1];
                if(rev==0) vec.push_back({sum,t[0][1]});
                else vec.push_back({t[0][1],sum});
                array<int,2> g=t.front();
                t.pop_front();
                for(int j=i-1;j>=0;j--){
                    array<int,2> f=s[j];
                    if(j==i-1&&t.size()>0) t[0][1]+=f[1];
                    else t.push_front(f);
                }
                for(int j=0;j<i;j++) s.pop_front();
                s[0][1]+=g[1];
                flag=true;
                break;
            }
        }            
        if(flag==false){
            for(int i=1;i<=(int)s.size();i+=2){
                if(abs((int)t.size()+i-((int)s.size()-i))<=1){
                    int sum=0;
                    for(int j=0;j<i;j++) sum+=s[j][1];
                    if(rev==0) vec.push_back({sum,0});
                    else vec.push_back({0,sum});
                    for(int j=i-1;j>=0;j--){
                        array<int,2> f=s[j];
                        t.push_front(f);
                    }
                    for(int j=0;j<i;j++) s.pop_front();
                    break;
                }
            }            
        }
    }
    if(s.size()<t.size()){
        swap(s,t);
        rev^=1;
    }
    //现在长度差 <=1 且开头不同，不断对消即可
    while(s.size()>1&&t.size()>1){
        array<int,2> fs=s.front();
        array<int,2> ft=t.front();
        s.pop_front();
        t.pop_front();
        if(rev==0) vec.push_back({fs[1],ft[1]});
        else vec.push_back({ft[1],fs[1]});
        s[0][1]+=ft[1];
        t[0][1]+=fs[1];
    }
    if(s.size()==2){
        array<int,2> fs=s.front();
        array<int,2> ft=t.front();
        if(rev==0) vec.push_back({fs[1],ft[1]});
        else vec.push_back({ft[1],fs[1]});
    }
    cout<<vec.size()<<"\n";
    for(array<int,2> now:vec) cout<<now[0]<<" "<<now[1]<<"\n";
    return 0;
}
```
