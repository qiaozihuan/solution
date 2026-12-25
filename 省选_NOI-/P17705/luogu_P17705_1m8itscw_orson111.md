很何意味的题。

题意里的英文是方便理解代码。

## 题意

$5$ 个神人打变种扑克，荷官 Myla 组织了一场 $T$ 轮的比赛，一开始每个人都有 $100$ 筹码。

Myla 每轮有十五张确定好的扑克牌，是标准的一副扑克牌去掉大小王共 $52$ 张牌中抽出来的，数值从小到大为 `2 3 4 5 6 7 8 9 10(T) J Q K A`。

每一轮分五个阶段：
-  发牌阶段（*Deal*）：荷官给每个人发两张底牌，没有筹码的人直接出局不拿牌。
-  翻牌前下注轮（*Preflop betting*）：每名玩家根据自己的底牌好坏可以选择弃牌（*Fold*），即放弃这一轮，或者跟注（*Call*），即跟注 $5$ 个筹码到奖池（*Pot*）中。
-  翻牌下注轮（*Flop betting*）：荷官发出三张公共的翻牌（*Flop*），每名玩家依旧可以选择弃牌或跟住，此时弃牌会丢失之前下注的筹码。
-  第三轮下注轮（原版德扑其实是有四轮下注的，这里姑且叫这次下注 *Turn-River betting*）：荷官又发出两张公共牌，叫转牌（*Turn*）和河派（*River*），下注规则和上一轮一样。
-  对决（*Showdown*）：所有未弃牌的人把底牌公开，每个人的底牌与公共牌（共 $7$ 张牌）可以组成一种最高的牌型，有五种牌型，从低到高：高牌（*High Card*），一张单独的牌，关键值即为这张牌的数值；对子（*One Pair*），两张数值相同的牌，关键值为两张牌的数值；三条（*Three of a Kind*），三张数值相同的牌，关键值类似；顺子（*Straight*），五张值连续的牌，有特例 `A2345`，关键值为最后一张牌；同花（*Flush*），五张同花色的牌，关键值为五张中最大的数值。最后比较谁的牌型更高，牌型一样比较关键值，关键值也一样比较座位顺序，获胜者拿到奖池中的所有筹码。

如果中间某个阶段只有一个人活着了，奖池就归他，这一轮立刻结束。

注意到一个人想活到对决需要付 $15$ 个筹码，但有人可能不够，所以他可以在翻牌前全下（*All in*），把所有筹码推进奖池，随后两轮就不用下注，直接进入对决。

$5$ 个人都有不同策略，这里不再阐述，要看去看题面，求最后每个人的筹码数量。

## 解

就是大模拟，这里讲一下一些细节和习惯：

- 可以维护一个消息列表，谁谁干了啥都写到列表里，方便调试。
- 把每一个人的策略写成一个函数，并在全局设一个变量表示现在是哪个阶段，方便对照题面。
- 注意全下也可以算作翻牌前下注时的跟注，也会影响到 Karas 的策略。
- 比较方便一点的话可以把 $2$ 当成 $0$，$3$当成 $1$，$A$ 当成 $12$，最后在计算顺子的时候特判 `12 0 1 2 3` 的情况。
- 可以设置一个 *Skip* 的操作，一个人弃牌了或者开始时没有筹码或者已经全下了就 *Skip* 掉他。
- 别把一个人的编号写错了。
- 发生了什么事情之后一定要判断是否只有一个人了，注意是每一次，包括发完底牌之后 Montagu 直接弃牌了。

::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll MX=2e6+9;
ll pot,pots[5],rnd,dealt,callcnt;
//rnd=0 deal-skip
//rnd=1 pre-flop
//rnd=2 flop
//rnd=3 turn-river
//rnd=4 showdown
bool folded[5],allin[5];
struct Card{
    ll suit,val;
}cards[5][2],comm[5],dealer[15];
Card i2c(ll x){return (Card){(x-1)/13,(x+11)%13};}
const Card nullcard={-1,-1};
char suits[4]={'C','S','D','H'},vals[13]={'2','3','4','5','6','7','8','9','T','J','Q','K','A'};
string name(Card c){return (string)""+suits[c.suit]+vals[c.val];}
ll msg_cnt;
string msgs[MX],players[5]={"Montagu","Molony","Hickok","Packer","Karas"};
void skip(ll id){
    msgs[++msg_cnt]=players[id]+" was skipped";
    if(!allin[id]&&!folded[id]) folded[id]=1;
}
void deal(ll id,Card a,Card b){
    msgs[++msg_cnt]=players[id]+" was dealt cards "+name(a)+" and "+name(b);
    cards[id][0]=a,cards[id][1]=b;
}
string cardname[5]={"Fold1","Fold2","Fold3","Turn","River"};
void deal(ll place,Card x){
    msgs[++msg_cnt]=cardname[place]+" was dealt with card "+name(x);
    comm[place]=x;
}
void fold(ll id){
    msgs[++msg_cnt]=players[id]+" folded";
    folded[id]=1;
}
void all_in(ll id){
    msgs[++msg_cnt]=players[id]+" went all-in";
    allin[id]=1,pot+=pots[id],pots[id]=0;
    callcnt++;
}
void call(ll id){
    msgs[++msg_cnt]=players[id]+" called";
    pot+=5,pots[id]-=5;
    callcnt++;
}
string types[5]={"High card","Pair","Three of a kind","Straight","Flush"};
struct Hand{
    ll type,rnk;
    bool operator<(Hand a)const{
        return type!=a.type?type<a.type:rnk<a.rnk;
    }
};
const Hand nullhand={0,-1};
bool has[4][13];
ll cntsuit[4],cntval[13];
Hand calc(vector<Card> vc){
    Hand ans=nullhand;
    memset(has,0,sizeof(has));
    memset(cntsuit,0,sizeof(cntsuit));
    memset(cntval,0,sizeof(cntval));
    for(ll i=0;i<vc.size();i++){
        has[vc[i].suit][vc[i].val]=1;
        cntsuit[vc[i].suit]++,cntval[vc[i].val]++;
    }
    for(ll i=0,lst;i<4;i++) if(cntsuit[i]>4){
        lst=-1;
        for(ll j=0;j<13;j++) if(has[i][j]) lst=j;
        ans=max(ans,(Hand){4,lst});
    }
    if(ans.rnk!=-1) return ans;
    for(ll i=0;i<9;i++)
        if(!!cntval[i]+!!cntval[i+1]+!!cntval[i+2]+!!cntval[i+3]+!!cntval[i+4]==5)
            ans=max(ans,(Hand){3,i+4});
    if(!!cntval[0]+!!cntval[1]+!!cntval[2]+!!cntval[3]+!!cntval[12]==5)
        ans=max(ans,(Hand){3,3});
    if(ans.rnk!=-1) return ans;
    for(ll i=0;i<13;i++)
        if(cntval[i]>2)
            ans=max(ans,(Hand){2,i});
    if(ans.rnk!=-1) return ans;
    for(ll i=0;i<13;i++)
        if(cntval[i]>1)
            ans=max(ans,(Hand){1,i});
    if(ans.rnk!=-1) return ans;
    for(ll i=0;i<13;i++)
        if(cntval[i])
            ans=max(ans,(Hand){0,i});
    return ans;
}
bool flush(vector<Card> vc){
    memset(cntsuit,0,sizeof(cntsuit));
    for(ll i=0;i<vc.size();i++)
        cntsuit[vc[i].suit]++;
    for(ll i=0;i<4;i++) if(cntsuit[i]>3) return 1;
    return 0;
}
bool straight(vector<Card> vc){
    memset(cntval,0,sizeof(cntval));
    for(ll i=0;i<vc.size();i++)
        cntval[vc[i].val]++;
    for(ll i=0;i<9;i++)
        if(!!cntval[i]+!!cntval[i+1]+!!cntval[i+2]+!!cntval[i+3]+!!cntval[i+4]>3)
            return 1;
    if(!!cntval[0]+!!cntval[1]+!!cntval[2]+!!cntval[3]+!!cntval[12]>3)
        return 1;
    return 0;
}
#define postflop(i) {cards[i][0],cards[i][1],comm[0],comm[1],comm[2]}
#define postriver(i) {cards[i][0],cards[i][1],comm[0],comm[1],comm[2],comm[3],comm[4]}
#define community vector<Card>({comm[0],comm[1],comm[2],comm[3],comm[4]})
ll thirdcomm(){
    ll vv[5]={comm[0].val,comm[1].val,comm[2].val,comm[3].val,comm[4].val};
    sort(vv,vv+5);
    return vv[2];
}
void Montagu(){
    if(folded[0]||allin[0]){skip(0);return;}
    if(rnd==0){
        if(pots[0]<15) fold(0);
        return;
    }
    if(rnd==1){
        if(cards[0][0].suit==cards[0][1].suit) call(0);
        else fold(0);
        return;
    }
    if(rnd==2){
        call(0);
        return;
    }
    if(rnd==3){
        if(calc(postriver(0)).type) call(0);
        else fold(0);
        return;
    }
}
void Molony(){
    if(folded[1]||allin[1]){skip(1);return;}
    if(rnd==1){
        if(pots[1]>=15) call(1);
        else if(cards[1][0].val==12&&cards[1][1].val==12) all_in(1);
        else fold(1);
        return;
    }
    if(rnd==2){
        if(calc(postflop(1)).type||straight(postflop(1))||flush(postflop(1))) call(1);
        else fold(1);
        return;
    }
    if(rnd==3){
        if(flush(community)) fold(1);
        else call(1);
        return;
    }
}
void Hickok(){
    if(folded[2]||allin[2]){skip(2);return;}
    if(rnd==1){
        if(cards[2][0].val==12||cards[2][1].val==12||abs(cards[2][0].val-cards[2][1].val)<3){
            if(pots[2]>=15) call(2);
            else all_in(2);
        }else fold(2);
        return;
    }
    if(rnd==2){
        if(comm[0].val==comm[1].val&&comm[0].val!=cards[2][0].val&&comm[0].val!=cards[2][1].val) fold(2);
        else if(comm[0].val==comm[2].val&&comm[0].val!=cards[2][0].val&&comm[0].val!=cards[2][1].val) fold(2);
        else if(comm[1].val==comm[2].val&&comm[1].val!=cards[2][0].val&&comm[1].val!=cards[2][1].val) fold(2);
        else call(2);
        return;
    }
    if(rnd==3){
        call(2);
        return;
    }
}
void Packer(){
    if(folded[3]||allin[3]){skip(3);return;}
    if(rnd==1){
        if(cards[3][0].val>9||cards[3][1].val>9){
            if(pots[3]>=15) call(3);
            else all_in(3);
        }else fold(3);
        return;
    }
    if(rnd==2){
        if(max(cards[3][0].val,cards[3][1].val)>=max(comm[0].val,max(comm[1].val,comm[2].val))) call(3);
        else fold(3);
        return;
    }
    if(rnd==3){
        Hand riverhand=calc(postriver(3));
        if(riverhand.type>1) call(3);
        else if(riverhand.type&&riverhand.rnk>thirdcomm()) call(3);
        else fold(3);
        return;
    }
}
void Karas(){
    if(folded[4]||allin[4]){skip(4);return;}
    if(rnd==1){
        if(callcnt==1){
            if(pots[4]>=15) call(4);
            else all_in(4);
        }else fold(4);
        return;
    }
    if(rnd==2){
        call(4);
        return;
    }
    if(rnd==3){
        call(4);
        return;
    }
}
string potss;
stringstream ss;
string potstr(){
    ss.clear(),potss="";
    ss<<pot,ss>>potss;
    return potss;
}
#define checkdead \
if(folded[0]+folded[1]+folded[2]+folded[3]+folded[4]==4){\
    msgs[++msg_cnt]=players[find(folded,folded+5,0)-folded]+" won "+potstr();\
    pots[find(folded,folded+5,0)-folded]+=pot;pot=0;\
    continue;\
}
int main(){
    fill(pots,pots+5,100);
    //for(ll i=0;i<5;i++) cin>>pots[i];
    ll T;
    cin>>T;
    while(T--){
        //for(ll i=0;i<5;i++) cout<<pots[i]<<endl;
        fill(folded,folded+5,0);
        fill(allin,allin+5,0);
        rnd=0,callcnt=0,dealt=0;
        for(ll i=0,x;i<15;i++) cin>>x,dealer[i]=i2c(x);
        //for(ll i=0;i<15;i++) cout<<name(dealer[i])<<" \n"[i==14];
        if(pots[0]) deal(0,dealer[dealt],dealer[dealt+1]),dealt+=2,Montagu();
        else skip(0);
        if(pots[1]) deal(1,dealer[dealt],dealer[dealt+1]),dealt+=2;
        else skip(1);
        if(pots[2]) deal(2,dealer[dealt],dealer[dealt+1]),dealt+=2;
        else skip(2);
        if(pots[3]) deal(3,dealer[dealt],dealer[dealt+1]),dealt+=2;
        else skip(3);
        if(pots[4]) deal(4,dealer[dealt],dealer[dealt+1]),dealt+=2;
        else skip(4);
        checkdead
        rnd=1;
        Montagu();checkdead
        Molony();checkdead
        Hickok();checkdead
        Packer();checkdead
        Karas();checkdead
        deal(0,dealer[dealt++]);
        deal(1,dealer[dealt++]);
        deal(2,dealer[dealt++]);
        rnd=2,callcnt=0;
        Montagu();checkdead
        Molony();checkdead
        Hickok();checkdead
        Packer();checkdead
        Karas();checkdead
        deal(3,dealer[dealt++]);
        deal(4,dealer[dealt++]);
        rnd=3,callcnt=0;
        Montagu();checkdead
        Molony();checkdead
        Hickok();checkdead
        Packer();checkdead
        Karas();checkdead
        rnd=4;
        Hand hands[5];
        for(ll i=0;i<5;i++)
            if(!folded[i]) hands[i]=calc(postriver(i));
            else hands[i]=nullhand;
        Hand mxhand=*max_element(hands,hands+5);
        for(ll i=4;i>=0;i--)
            if(hands[i].type==mxhand.type&&hands[i].rnk==mxhand.rnk&&pot)
                msgs[++msg_cnt]=players[i]+" won "+potstr(),pots[i]+=pot,pot=0;
    }
    for(ll i=0;i<5;i++) cout<<pots[i]<<endl;
    //for(ll i=1;i<=msg_cnt;i++)
    //    cout<<msgs[i]<<endl;
    return 0;
}
```
::::
