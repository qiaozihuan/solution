题意：见原题面。

---

长度用 $\le O(n\log n)$ 的方法怎么求都可以。这个不是重点。

对一个 LIS 子序列，要满足 $2$ 个条件：

- 数值递增。
- 在原排列中下标递增。

不容易发现可以将原排列拆成若干层，每层保留原有的顺序（下标递增），每个 LIS 序列是第 $1,2,\cdots,len$ 层各选一个数构成的。

其中，若以第 $i$ 个数为结尾的 LIS 长度最大为 $f_i$，则第 $i$ 个数属于第 $f_i$ 层。

::::info[神秘理解为什么这么放。]
不太会啊，感性理解是为了使选择的长度尽可能长，个数尽可能多。首先不能放在 $>f_i$ 层的位置，否则由 $f_i$ 定义不可能被选到，其次若放在 $<f_i$ 的位置，会使 LIS 长度不够。
::::

如果按照这个规则分类数字，每一层如果下标递增，则数值一定递减。

::::info[选择策略。]{open}

很显然。

直接按下标从小到大选，从当前层选下一层比当前选择**下标更大**且**数值更大**且未被选的数字即可。

按下标从小到大选的原因是，对下一层某个数，当前层能够选这个数的数一定是当前层中连续的，是一个区间，且对下一层后面数字，与当前层对应的可选择区间是**逐渐靠后**的。为了选下一层这个数，肯定是尽可能选当前层这个数对应区间中靠前的数。这一步是贪心可得的。~~被自己的混乱语言能力畏惧了。~~


这里有一些细节：

- 直接遍历是超时的，可以在每个层维护 $pre_i$ 表示下一个将要处理的数，代表前面的数都处理过了。注意只要处理过，无论当初有没有选，现在都不能再选（选了会不合法）。具体见下两条。
- 如果与下一层相比**下标**不合法，则是下一层的下标过小，当前层可选的所有数下标都大于下一层那个数，下一层那个数不合法，让下一层 $pre$ 后移。
- 同理，如果与下一层相比**数值**不合法，则是当前层的数值过大，下一层层可选的所有数数值都小于当前层这个数，这个数不合法，让当前层 $pre$ 后移。注意这里可能有连锁反应，后移完后当前层与上一层间可能会不合法，所以比较好的实现是退回上一层重新从 $pre$ 处选择。
- 如果一层数处理完了没有能选的，说明选不了了，直接结束。

::::

用 `vector` 之类的模拟一下即可。

::::success[代码。]

```
int n,a[N],b[N],len,f[N],pre[N];
vector<pii> g[N];
vector<int> ans[N];
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	
    cin>>n;
    rep(i,1,n){
        cin>>a[i];
    }

    rep(i,1,n){
        if(b[len]<a[i]){
            ++len;b[len]=a[i];
            f[i]=len;
        }else{
            csti p=upper_bound(b+1,b+len+1,a[i])-b;
            f[i]=p;
            b[p]=a[i];
        }
        //cout<<i<<' '<<f[i]<<'\n';
    }
    rep(i,1,n){
        g[f[i]].eb(mkp(i,a[i]));
    }
    int cnt=0;
    while(true){
        int prex=0,prey=0;
        int now=1;
        if(pre[1]>=g[1].size()){
            break;
        }
        ans[cnt+1].eb(g[1][pre[1]].fi);
        prex=g[1][pre[1]].fi,prey=g[1][pre[1]].se;
        pre[1]++;
        while(now<len){
            while(pre[now+1]!=g[now+1].size()){
                cst pii P=g[now+1][pre[now+1]];
                if(prex<P.fi){
                    break;
                }
                pre[now+1]++;
            }
            if(pre[now+1]==g[now+1].size()){
                prex=-1;break;
            }
            cst pii P=g[now+1][pre[now+1]];
            //cout<<cnt<<" "<<now<<" "<<prex<<" "<<prey<<": "<<pre[now+1]<<"  "<<P.fi<<" "<<P.se<<'\n';
            if(prey>P.se){
                --now;
                ans[cnt+1].pop_back();
                if(now<0){
                	break;
				}else if(!now){
					prex=prey=0;
				}else{
					prex=ans[cnt+1][now-1];
					prey=a[prex];
				}
                //pre[now+1]++;
            }else{
                ++now;
                ans[cnt+1].eb(P.fi);
                prex=P.fi,prey=P.se;
                pre[now]++;
            }
            //cout<<now<<" now\n";
        }
        if(prex==-1){
            break;
        }
        cnt++;
    }
    cout<<cnt<<" "<<len<<'\n';
    rep(i,1,cnt){
        for(csti y:ans[i]){
            cout<<y<<' ';
        }cout<<'\n';
    }
	return 0;
}
```

::::
