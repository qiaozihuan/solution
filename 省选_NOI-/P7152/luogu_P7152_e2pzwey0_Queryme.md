很好的题目。本题解参考 [@pmt2018](https://www.luogu.com.cn/user/58532) 做法并补充 $n^2$ 做法。  

注意对原串的操作，强制力要求我们必须在每个相邻且相同的字符间划分，且不能在不相同字符间划分。这有一个很强的充要条件的导向性，它指示我们最后形成的结果串及其划分方案满足两个特点：  

- 在当前划分方案下，每个划分段内没有相邻相同字符。
- 上一个段的首与下一个段的尾字符相同。因为这样它们反转前才会挨着。

这是一个充要条件，且对确定的结果串的某种确定合法划分一定唯一映射一个确定初始串。所以问题已经变成了要求出合法划分的方案数，直接考虑 dp。  

## $O(n^2)$ 55pts

你考虑什么东西是我们需要记录的，从线性 dp 的角度来考虑，我们对这个序列进行连续段划分，记录前面划分好的段的信息即可。  

对于这一题来说，我们已经得到了上面合法划分的两个充要条件，所以状态必须存一个段的开头字符（以便保证下一个段的末尾与上一个段开头相同），以及这个段的末尾，以及当前处理到第几个字符。但是显然我们知道现在处理到第几个字符就等价于知道了这个段的末尾字符，所以我们直接存一个开头和当前位置即可。  

定义 $f_{i,c}$ 表示已经处理到了第 $i$ 个字符，且本段的开头为 $c$ 的方案数。枚举上一段末尾的位置 $j$，定义辅助数组 $g_{x,y}$ 为在 $[j+1,i]$ 中合法放置字符且开头为字符 $x$，结尾为字符 $y$ 的方案数，则转移：  
$$
f_{i,c}=\sum^{i-1}_{j=0}f_{j,y}\times g_{x,y}
$$
其中 $y$ 是 $s[i]$ 处字符。本质上是枚举了一个断点，做一个套路乘法原理的转移。  

对 $g$ 的转移为：
$$
g_{x,z}=\sum_{y,x\neq y}g_{y,z}
$$

![](https://cdn.luogu.com.cn/upload/image_hosting/on9sxmzm.webp)

其中 $x$ 是 $s[j]$ 处的字符，表示目前这一段的左端点。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=1e6+10,mod=1e9+7;
string s;
ll f[N][5];
int id(char ch){
    if(ch=='A') return 0;
    else if(ch=='G') return 1;
    else if(ch=='C') return 2;
    else if(ch=='T') return 3;
    return 4;
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>s;
    f[0][0]=f[0][1]=f[0][2]=f[0][3]=1;
    for(int i=0;i<s.size();i++){
        ll g[4][4]={};
        for(int x=0;x<4;x++){
            if(s[i]=='?'||id(s[i])==x) g[x][x]=1;
        }
        //最后一段的左端点
        for(int j=i;j>=0;j--){
            if(j<i){
                ll ng[4][4]={};
                //新加入s[j]，在这里把g滚动一下
                for(int x=0;x<4;x++){
                    if(s[j]!='?'&&id(s[j])!=x) continue;
                    for(int y=0;y<4;y++){
                        if(x==y) continue;
                        for(int z=0;z<4;z++){
                            ng[x][z]=(ng[x][z]+g[y][z])%mod;
                        }
                    }
                }
                memcpy(g,ng,sizeof(g));
            }
            for(int x=0;x<4;x++){
                for(int y=0;y<4;y++){
                    f[i+1][x]=(f[i+1][x]+f[j][y]*g[x][y])%mod;
                }
            }
        }
    }
    ll ans=0;
    for(int i=0;i<5;i++){
        ans+=f[s.size()][i];
        ans%=mod;
    }
    cout<<ans<<"\n";
    return 0;
}
```

## $O(4^4n)$ 100pts

我们不难发现，线性 dp 这么慢的瓶颈事实上是在对 $i,j$ 的枚举，因为扫一遍序列是必要的，但是我们还需要不断枚举这个序列与上一段的分界位置，来计算扫描到 $i$ 有多少合法序列。因为这个分界点在哪都可以，我们不得不将扫过的序列再扫一遍。  

观察转移，这个 $j$ 真的是必要的转移吗？显然不是，事实上我们从始至终转移关注的都是字符相同 or 不相同的约束，至于这个段怎么分，分成什么形态，好像与答案关系是不大的。尝试优化状态，只考虑需要记录哪些字符。  

（如图，$j$ 的具体位置与答案并没有关系。） 

![](https://cdn.luogu.com.cn/upload/image_hosting/p1qu8sbs.webp)

如果我们还是只记录这一段的信息那还是得枚举上一段，所以我们把上一段的状态信息干脆压进来，反正只跟上一段有关，跟更前面的无关了。  

显然还是需要记录上一段的首字母。然后本段的开头也是要记录的，因为我们状态转移中需要考虑是继续延伸这一段还是另起一段，如果另起一段，那么本段的开头将变成下一个状态中上一段的开头，也是必要信息。并且还要记录本段的结尾，以及当前扫描到了第几位字符。所以这里一共有 $4$ 维状态，但是显然扫描到第几位这一维可以直接滚掉，所以就 $3$ 维常数数组 $f_{a,b,c}$，其中 $a,b,c$ 分别表示上一段开头，这一段开头，这一段末尾。设我们当前考虑到字符 $d$。  

如图，绿线表示应当相同，红线表示应当不相同。  

![](https://cdn.luogu.com.cn/upload/image_hosting/on5etrmn.webp)

设目前这一位字符为 $d$，问号特判一下。考虑转移形式，那你状态都出来了，转移不就是一眼吗？  

- 考虑这一位继续压入目前这一段，为了保证本段中没有相邻重复字符，转移条件是 $c\neq d$。于是 $f'_{a,b,d}+=f_{a,b,c}$。
- 考虑另起一段，需要保证上一段开头是下一段的末尾，即 $a=c$，如果是刚开始的第一段，可以忽略此条件。然后原来的本段的开头变成新状态中上一段的开头，新段中只有 $d$ 一个字符。转移为 $f'_{b,d,d}+=f_{a,b,c}$。

统计答案的时候，对整个序列被分成一段的情况要单独统计。  

至此复杂度做到 $O(4^4n)$。  

本质就是一个观察并对状态进行优化的题目。  

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=1e6+10,mod=1e9+7;
string s;
ll f[5][4][4],g[5][4][4],ans;
int id(char ch){
    if(ch=='A') return 0;
    else if(ch=='G') return 1;
    else if(ch=='C') return 2;
    else if(ch=='T') return 3;
    return 4;
}
void add(ll &x,ll y){
    x=(x+y)%mod;
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>s;
    if(s[0]=='?'){
        for(int i=0;i<4;i++){
            f[4][i][i]=1;
        }
    }else{
        f[4][id(s[0])][id(s[0])]=1;
    }
    for(int i=1;i<s.size();i++){
        memset(g,0,sizeof g);
        for(int a=0;a<5;a++){
            for(int b=0;b<4;b++){
                for(int c=0;c<4;c++){
                    for(int d=0;d<4;d++){
                        if(s[i]=='?'||id(s[i])==d){
                            if(c!=d){
                                add(g[a][b][d],f[a][b][c]);
                            }
                            if(a==4||a==c){
                                add(g[b][d][d],f[a][b][c]);
                            }
                        }
                    }
                }
            }
        }
        memcpy(f,g,sizeof f);
    }
    for(int i=0;i<4;i++){
        for(int j=0;j<4;j++){
            add(ans,f[i][j][i]);
            add(ans,f[4][i][j]);
        }
    }
    cout<<ans<<"\n";
    return 0;
}
```
求赞求关注！
