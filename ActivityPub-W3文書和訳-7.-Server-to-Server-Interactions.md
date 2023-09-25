https://www.w3.org/TR/activitypub/#delivery

<table>
<tr>
<td>
7. Server to Server Interactions
</td>
<td>
</td>
</tr>

<tr>
<td>
Servers communicate with other servers and propagate information across the social graph by posting activities to actors' [inbox](https://www.w3.org/TR/activitypub/#inbox) endpoints. An Activity sent over the network SHOULD have an id, unless it is intended to be transient (in which case it MAY omit the id).
</td>
<td>
サーバーは他のサーバーと通信し、アクターの[inbox](https://www.w3.org/TR/activitypub/#inbox)エンドポイントにアクティビティを投稿することで、ソーシャルグラフ全体に情報を伝播します。ネットワーク経由で送信されるアクティビティは、一時的なものであることが意図されていない限り（その場合はidを省略してもよい）、idを持つべきです（SHOULD）。
</td>
</tr>


<tr>
<td>
POST requests (eg. to the inbox) MUST be made with a Content-Type of application/ld+json; profile="https://www.w3.org/ns/activitystreams" and GET requests (see also [3.2 Retrieving objects](https://www.w3.org/TR/activitypub/#retrieving-objects)) with an Accept header of application/ld+json; profile="https://www.w3.org/ns/activitystreams". Servers SHOULD interpret a Content-Type or Accept header of application/activity+json as equivalent to application/ld+json; profile="https://www.w3.org/ns/activitystreams" for server-to-server interactions.
</td>
<td>
POSTリクエスト(受信トレイなど)は、Content-Typeをapplication/ld+json; profile="https://www.w3.org/ns/activitystreams "とし、GETリクエスト(3.2 オブジェクトの取得も参照)はAcceptヘッダーをapplication/ld+json; profile="https://www.w3.org/ns/activitystreams "としなければならない[MUST]。サーバーは、application/activity+jsonのContent-TypeまたはAcceptヘッ ダーを、サーバー間のやりとりではapplication/ld+json; profile="https://www.w3.org/ns/activitystreams "と等価であると解釈するべきで ある[SHOULD]。
</td>
</tr>


<tr>
<td>
In order to propagate updates throughout the social graph, Activities are sent to the appropriate recipients. First, these recipients are determined through following the appropriate links between objects until you reach an actor, and then the Activity is inserted into the actor's inbox ([delivery](https://www.w3.org/TR/activitypub/#delivery)). This allows recipient servers to:

- conduct any side effects related to the Activity (for example, notification that an actor has liked an object is used to update the object's like count);
- deliver the Activity to recipients of the original object, to ensure updates are propagated to the whole social graph (see [inbox delivery](https://www.w3.org/TR/activitypub/#inbox-forwarding)).
</td>
<td>
ソーシャルグラフ全体にアップデートを伝播するために、アクティビティは適切な受信者に送信されます。まず、アクターに到達するまでオブジェクト間の適切なリンクをたどって受信者を決定し、アクティビティをアクターの受信箱に挿入します（配信）。これにより、受信者サーバーは次のことができるようになります：

- アクティビティに関連する副次的効果を実行する（たとえば、アクターがオブジェクトに「いいね！」を押したという通知は、オブジェクトの「いいね！」カウントを更新するために使用されます）；
- アクティビティを元のオブジェクトの受信者に配信し、ソーシャルグラフ全体に更新が伝わるようにする（受信箱配信を参照）。
</td>
</tr>


<tr>
<td>
Delivery is usually triggered by, for example:

- an Activity being created in an actor's outbox with their Followers Collection as the recipient.
- an Activity being created in an actor's outbox with directly addressed recipients.
- an Activity being created in an actors's outbox with user-curated collections as recipients.
- an Activity being created in an actor's outbox or inbox which references another object.
</td>
<td>
配信は通常、次のような場合にトリガーされます：

- アクティビティがアクターの送信トレイに作成され、そのアクターのフォロワーコレクションが受信者として設定されている場合。
- アクターの送信トレイに作成されたアクティビティで、受信者が直接指定されている場合。
- アクターの送信トレイに、ユーザーが作成したコレクションを受信者としてアクティビティが作成された場合。
- アクターの送信トレイまたは受信トレイに作成され、他のオブジェクトを参照しているアクティビティ。
</td>
</tr>


<tr>
<td>
Servers performing delivery to the inbox or sharedInbox properties of actors on other servers MUST provide the object property in the activity: Create, Update, Delete, Follow, Add, Remove, Like, Block, Undo. Additionally, servers performing server to server delivery of the following activities MUST also provide the target property: Add, Remove.
</td>
<td>
他のサーバー上のアクタの受信トレイまたは sharedInbox プロパティへの配信を実行するサーバーは、アクティビティでオブジェクト プロパティを提供しなければなりません (MUST)： Create、Update、Delete、Follow、Add、Remove、Like、Block、Undo。さらに、以下のアクティビティのサーバー間配信を行うサーバーは、ターゲットプロパティも提供しなければなりません（MUST）： 追加、削除。
</td>
</tr>


<tr>
<td>
HTTP caching mechanisms [[RFC7234](https://www.w3.org/TR/activitypub/#bib-RFC7234)] SHOULD be respected when appropriate, both when receiving responses from other servers as well as sending responses to other servers.
</td>
<td>
HTTPキャッシュの仕組み[RFC7234]は、他のサーバーから応答を受け取るときも、他のサーバーに応答を送るときも、適切な場合は尊重されるべきである[SHOULD]。
</td>
</tr>
</table>

<table>
<tr>
<td>
7.1 Delivery
</td>
<td>
</td>
</tr>


<tr>
<td>
The following is required by federated servers communicating with other federated servers only.
</td>
<td>
以下は、他の連携サーバーと通信する連携サーバーにのみ必要である。
</td>
</tr>


<tr>
<td>
An activity is delivered to its targets (which are [actors](https://www.w3.org/TR/activitypub/#actors)) by first looking up the targets' inboxes and then posting the activity to those inboxes. Targets for delivery are determined by checking the [ActivityStreams audience targeting](https://www.w3.org/TR/activitystreams-vocabulary/#audienceTargeting); namely, the to, bto, cc, bcc, and audience fields of the activity.
</td>
<td>
アクティビティは、まずターゲットの受信トレイを調べてから、それらの受信トレイにアクティビティを投稿することで、ターゲット（アクターです）に配信されます。配信のターゲットは、ActivityStreamsのオーディエンスターゲティング、つまりアクティビティのto、bto、cc、bcc、およびaudienceフィールドをチェックすることによって決定されます。
</td>
</tr>


<tr>
<td>
The [inbox](https://www.w3.org/TR/activitypub/#inbox) is determined by first [retrieving the target actor's JSON-LD representation](https://www.w3.org/TR/activitypub/#retrieving-objects) and then looking up the inbox property. If a recipient is a Collection or OrderedCollection, then the server MUST dereference the collection (with the user's credentials) and discover inboxes for each item in the collection. Servers MUST limit the number of layers of indirections through collections which will be performed, which MAY be one.
</td>
<td>
受信トレイは、まずターゲットアクターの JSON-LD 表現を取得し、次に inbox プロパティを検索することで決定されます。受信者がCollectionまたはOrderedCollectionの場合、サーバーは(ユーザーのクレデンシャルで)コレクションを参照し、コレクション内の各アイテムの受信トレイを発見しなければならない(MUST)。サーバーは、実行されるコレクションを介した間接参照のレイヤー数を制限しなければならない[MUST]。
</td>
</tr>


<tr>
<td>
Servers MUST de-duplicate the final recipient list. Servers MUST also exclude actors from the list which are the same as the actor of the Activity being notified about. That is, actors shouldn't have their own activities delivered to themselves.
</td>
<td>
サーバーは最終受信者リストの重複を削除しなければならない[MUST]。サーバーはまた、通知されるアクティビティのアクターと同じアクターをリストから除外しなければならない(MUST)。つまり、アクタは自分自身のアクティビティを自分自身に配信させるべきではありません。
</td>
</tr>


<tr>
<td>
NOTE: Silent and private activities
What to do when there are no recipients specified is not defined, however it's recommended that if no recipients are specified the object remains completely private and access controls restrict the access to object. If the object is just sent to the "public" collection the object is not delivered to any actors but is publicly viewable in the actor's outbox.
</td>
<td>
注：無言の非公開活動
受信者が指定されていない場合の動作は定義されていませんが、受信者が指定されていない場合、オブジェクトは完全にプライベートのままとし、アクセス制御によってオブジェクトへのアクセスを制限することをお勧めします。オブジェクトが "public" コレクションに送信された場合、オブジェクトはどのアクターにも配信されませんが、アクターの送信トレイで公開されます。
</td>
</tr>


<tr>
<td>
An HTTP POST request (with authorization of the submitting user) is then made to the [inbox](https://www.w3.org/TR/activitypub/#inbox), with the Activity as the body of the request. This Activity is added by the receiver as an item in the [inbox](https://www.w3.org/TR/activitypub/#inbox) OrderedCollection. Attempts to deliver to an inbox on a non-federated server SHOULD result in a 405 Method Not Allowed response.
</td>
<td>
その後、HTTP POSTリクエスト(送信ユーザの承認が必要)が、リクエストのボディとしてActivityを指定してinboxに送信される。このActivityは受信者によってinboxのOrderedCollectionにアイテムとして追加される。federatedでないサーバーのinboxに配信しようとすると、405 Method Not Allowedのレスポンスが返ってくるべきです(SHOULD)。
</td>
</tr>


<tr>
<td>
For federated servers performing delivery to a third party server, delivery SHOULD be performed asynchronously, and SHOULD additionally retry delivery to recipients if it fails due to network error.
</td>
<td>
サードパーティサーバーへの配送を実行する連携サーバーの場合、配送は非同期に実行されるべきであ り[SHOULD]、さらに、ネットワークエラーによって配送に失敗した場合、受信者への配送 を再試行するべきである[SHOULD]。
</td>
</tr>


<tr>
<td>
Note: Activities being distributed between actors on the same origin may use any internal mechanism, and are not required to use HTTP.
</td>
<td>
注：同じオリジン上のアクター間で分配されるアクティビティは、任意の内部メカニズムを使用することができ、HTTPを使用する必要はありません。
</td>
</tr>


<tr>
<td>
NOTE: Relationship to Linked Data Notifications
While it is not required reading to understand this specification, it is worth noting that ActivityPub's targeting and delivery mechanism overlaps with the [Linked Data Notifications](https://www.w3.org/TR/ldn/) specification, and the two specifications may interoperably combined. In particular, the inbox property is the same between ActivityPub and Linked Data Notifications, and the targeting and delivery systems described in this document are supported by Linked Data Notifications. In addition to JSON-LD compacted ActivityStreams documents, Linked Data Notifications also supports a number of RDF serializations which are not required for ActivityPub implementations. However, ActivityPub implementations which wish to be more broadly compatible with Linked Data Notifications implementations may wish to support other RDF representations.
</td>
<td>
注：Linked Data Notificationsとの関係
この仕様を理解するために必読ではないが、ActivityPubのターゲティングと配信の仕組みは、Linked Data Notificationsの仕様と重複しており、2つの仕様が相互運用可能に組み合わされていることは注目に値する。特に、inboxプロパティはActivityPubとLinked Data Notificationsで共通であり、このドキュメントで説明されているターゲティングと配信システムはLinked Data Notificationsでサポートされている。JSON-LDでコンパクト化されたActivityStreams文書に加え、Linked Data Notificationsは、ActivityPub実装には必要ない多くのRDFシリアライゼーションもサポートしている。しかし、Linked Data Notificationの実装とより広く互換性を持ちたいActivityPubの実装は、他のRDF表現をサポートすることを望むかもしれない。
</td>
</tr>
</table>

