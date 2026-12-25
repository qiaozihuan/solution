史诗级分讨王！写一篇题解纪念一下自己的恶臭做法。

---------------

容易想到（也可以通过观察样例）我们构造不回文串应当通过构造两个不同字符配对的方式，这样配对显然会达到答案上界，并且我们可以不关心这两个字符的位置，只要知道它们不相同就行了。

两两配对，容易想到应用绝对众数（出现次数严格大于一半的字符）。

### 如果不存在绝对众数

我们直接把所有字符按照在字母表中的顺序为第一关键字，所在位置为第二关键字排序，然后从中间掰开，从两半的最左边开始一一匹配。由于不存在绝对众数，这样配对完肯定不存在相同字符的配对。

唯一的问题是如果串长是奇数，最后会剩一个字符，但是可以发现这个字符和某一半的开头一定不是同一个字符（否则这两个字符之间都是相同的字符，就有绝对众数了）。所以直接把这个字符扔到两半开头的匹配里面构成一个长度为 $3$ 的非回文串就可以了。

很明显，因为非回文串的长度至少是 $2$，我们这样做一定给这种情况取到了上界。

### 如果存在绝对众数

令绝对众数那种字符是 $c$。其他字符统称为 $t$。

考虑每一个非回文串里面至少有两种字符，所以答案上界应该是所有 $t$ 的数量。

先判定掉 $t$ 的个数为 $0$ 的情况无解，也就是所有字符都一样。

考虑继承刚才的想法，我们继续一一匹配，但是这样造成的问题是最后剩下一堆 $c$，这些 $c$ 需要妥善处理。随便乱插回去可能导致一些匹配恰好变成奇回文串。

考虑如果剩下偶数个 $c$，我们可以直接插回去。因为每个匹配长度为 $2$，并且里面只有恰好一个非 $c$ 的字符，我们插偶数个 $c$ 回去绝不可能让它变成偶回文串。这种情况就解决了。

如果剩下奇数个 $c$，我们可以把第一对匹配拿出来，并且留下位置最靠后的一个 $c$，剩下的转化为偶数插到第一对匹配里面，考虑最后这一个怎么办。

考虑排除被回插的第一对匹配之后，如果存在 $tc$ 状的匹配（$t$ 在 $a$ 前面），那么我们可以直接把最后一个 $c$ 扔过去，$tcc$ 显然是不回文的。这种情况就解决了。

如果不存在，那么除了第一对匹配的所有匹配应该都长成 $ct$ 状，而第一对匹配现在应该形如 $ccc\dots ctccc\dots c$。

考虑如果不存在 $ct$ 状匹配，那么相当于整个串里面只能找出来一对匹配，也就是只有一个字符 $t$，其他全是 $c$。这种情况如果原串是回文就无解，否则答案就是原串，直接特判掉。

考虑存在 $ct$ 状匹配时怎么把它利用起来调整。我们考虑刻画第一对匹配的形态。

下面令第一对匹配的 $t$ 前面 $c$ 的个数为 $l$，后面 $c$ 的个数为 $r$。

#### 如果 $r=l$

可以发现这不可能发生，刚才的构造满足了第一对匹配不可能现在就是回文的。

#### 如果 $|r-l|>1$

此时直接把最后一个 $c$ 丢进第一对匹配绝不会使它成为回文串（偶回文串显然不行，奇回文串无法使得 $t$ 两边字符 $c$ 数量相同），所以直接丢进去就行。

#### 如果 $r=l+1$

此时 $t$ 右侧肯定存在 $c$，而现在等待插回去的最后一个 $c$ 肯定在所有 $c$ 的右侧（我们钦定了留下位置最靠后的一个 $c$）。所以直接插给第一对匹配是贡献给 $r$ 的，不会使得 $l$ 变大导致不合法。

#### 如果 $l=r+1$

考虑这最后一个 $c$ 相对 $t$ 的位置，如果在 $t$ 前面那就无所谓了，可以直接插回去贡献给 $l$，不会导致不合法。

麻烦的是在 $t$ 后面，我们回顾现在整个东西的形态应该是：

$$
c\dots ctc\dots c\ \ ct\ \cdots\ ct\ \ ct\ \ c 
$$

也就是被插回去的第一对匹配，若干个 $ct$，还有最后那个要插回去的字符。

经过一些尝试我们可以发现，我们可以魔改一下前两对匹配，然后把这最后一个字符带回去。我们把第一个匹配左边的 $c$ 拆下来，因为这些 $c$ 在第一个 $t$ 左边，所以肯定也在第二个 $t$ 左边，这样第一个匹配变成 $tc\dots c$，第二个匹配变成 $c\dots ct$，此时再把最后剩下的那个 $c$ 给第一个就行了。

于是所有情况全都考虑到了！直接做完了！想清楚了就很好写。

史山级代码：

```cpp
int id,tc;
int n;
char c[N];
int bol[26];
pair <char,int> d[N];
vector <int> pos;
vector <int> mch;
int maxn;
void solve(){
    cin>>n;
    maxn=0;
    pos.clear();
    mch.clear();
    fr1(i,0,25) bol[i]=0;
    fr1(i,1,n) cin>>c[i],d[i]=mp(c[i],i);
    fr1(i,1,n) bol[c[i]-'a']++;
    bool flg=1;
    fr1(i,0,25) flg&=(bol[i]<=n/2);
    fr1(i,0,25) maxn=max(maxn,bol[i]);
    sort(d+1,d+n+1);
    if(flg){
        if(n&1){
            cout<<"Huoyu\n";
            cout<<n/2<<'\n';
            fr1(i,2,n/2) cout<<"2 "<<min(d[i].se,d[i+n/2].se)<<" "<<max(d[i].se,d[i+n/2].se)<<'\n';
            int tmp[4];
            tmp[1]=d[1].se,tmp[2]=d[n/2+1].se,tmp[3]=d[n].se;
            sort(tmp+1,tmp+4);
            cout<<"3 "<<tmp[1]<<" "<<tmp[2]<<" "<<tmp[3]<<'\n';
        }
        else{
            cout<<"Huoyu\n";
            cout<<n/2<<'\n';
            fr1(i,1,n/2) cout<<"2 "<<min(d[i].se,d[i+n/2].se)<<" "<<max(d[i].se,d[i+n/2].se)<<'\n';
        }
    }
    else{
        if(maxn==n) return cout<<"Shuiniao\n",void();
        fr1(i,1,n){
            if(bol[c[i]-'a']==maxn) pos.pb(i);
            else mch.pb(i); 
        }
        // cout<<"!"<<pos.size()<<" "<<mch.size()<<'\n';
        int rem=mch.size();
        if((pos.size()-mch.size())&1){
            vector <vector<int>> ans;
            bool flg=0;
            fr1(i,1,mch.size()-1){
                // cout<<"?"<<pos[i]<<" "<<mch[i]<<endl;
                // vector <int> tmp;
                if(pos[i]<mch[i]) ans.pb({pos[i],mch[i]});
                else if(flg) ans.pb({pos[i],mch[i]});
                else ans.pb({pos[i],mch[i],pos.back()}),flg=1;
            }  
            vector <int> tmp;
            int lefa=0,riga=0;
            fr1(i,rem,(int)pos.size()-2) tmp.pb(pos[i]),lefa+=(pos[i]<mch[0]),riga+=(pos[i]>mch[0]);
            lefa+=(pos[0]<mch[0]),riga+=(pos[0]>mch[0]);
            tmp.pb(pos[0]);
            tmp.pb(mch[0]);
            ans.pb(tmp);
            if(!flg){
                if(ans.size()==1){
                    bool flg=0;
                    fr1(i,1,n/2) flg|=(c[i]!=c[n-i+1]);
                    if(flg){
                        cout<<"Huoyu\n";
                        cout<<"1\n";
                        cout<<n<<" ";
                        fr1(i,1,n) cout<<i<<" ";
                        cout<<'\n';
                    }
                    else return cout<<"Shuiniao\n",void();
                }
                else{
                    if(lefa==riga+1&&pos.back()>mch[0]){
                        ans.pop_back();
                        tmp.clear();
                        ans[0].pb(pos[0]);
                        fr1(i,rem,(int)pos.size()-2){
                            if(pos[i]<mch[0]) ans[0].pb(pos[i]);
                            else tmp.pb(pos[i]);
                        }
                        tmp.pb(mch[0]);
                        tmp.pb(pos.back());
                        ans.pb(tmp);
                        // cout<<"!"<<endl;
                    }
                    else if(lefa+1==riga&&pos.back()<mch[0]) throw("impossible");
                    else ans[ans.size()-1].pb(pos.back());
                    cout<<"Huoyu\n";
                    cout<<ans.size()<<'\n';
                    for(auto i:ans){
                        sort(i.begin(),i.end());
                        cout<<i.size()<<' ';
                        for(auto j:i) cout<<j<<' ';
                        cout<<'\n';
                    }
                }
            }
            else{
                cout<<"Huoyu\n";
                cout<<ans.size()<<'\n';
                for(auto i:ans){
                    sort(i.begin(),i.end());
                    cout<<i.size()<<' ';
                    for(auto j:i) cout<<j<<' ';
                    cout<<'\n';
                }
            }
        }
        else{
            vector <vector<int>> ans;
            fr1(i,1,mch.size()-1){
                // cout<<"?"<<pos[i]<<" "<<mch[i]<<endl;
                // vector <int> tmp;
                ans.pb({pos[i],mch[i]});
            }  
            vector <int> tmp;
            fr1(i,rem,pos.size()-1) tmp.pb(pos[i]);
            tmp.pb(pos[0]);
            tmp.pb(mch[0]);
            ans.pb(tmp);
            cout<<"Huoyu\n";
            cout<<ans.size()<<'\n';
            for(auto i:ans){
                sort(i.begin(),i.end());
                cout<<i.size()<<' ';
                for(auto j:i) cout<<j<<' ';
                cout<<'\n';
            }
        }
    }
}
// #define Shun cute
int main(){
#ifdef Shun
    freopen("anti2.in","r",stdin);
    freopen("anti.out","w",stdout);
#endif
    ios::sync_with_stdio(false);
    cin>>id>>tc;
    while(tc--) solve();
    ET;
}
//ALL FOR Zhang Junhao.
```
