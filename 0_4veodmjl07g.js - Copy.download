;!function(){try { var e="undefined"!=typeof globalThis?globalThis:"undefined"!=typeof global?global:"undefined"!=typeof window?window:"undefined"!=typeof self?self:{},n=(new e.Error).stack;n&&((e._debugIds|| (e._debugIds={}))[n]="e2914b93-8e09-6181-0d73-b5cfc1723b7b")}catch(e){}}();
(globalThis.TURBOPACK||(globalThis.TURBOPACK=[])).push(["object"==typeof document?document.currentScript:void 0,5620,e=>{"use strict";var t=e.i(389959),n=e.i(627871),o=e.i(285296);e.s(["default",0,function(){var e=t.useContext(o.Context);return(0,n.invariantIntlContext)(e),e}])},864300,e=>{"use strict";var t=e.i(5620);e.s(["useIntl",()=>t.default])},847159,e=>{"use strict";var t=e.i(274466),n=e.i(389959),o=e.i(627871),s=e.i(5620);function a(e){var t=(0,s.default)(),o=t.formatMessage,a=t.textComponent,i=void 0===a?n.Fragment:a,r=e.id,l=e.description,c=e.defaultMessage,d=e.values,u=e.children,p=e.tagName,m=void 0===p?i:p,g=o({id:r,description:l,defaultMessage:c},d,{ignoreTag:e.ignoreTag});return"function"==typeof u?u(Array.isArray(g)?g:[g]):m?n.createElement(m,null,g):n.createElement(n.Fragment,null,g)}a.displayName="FormattedMessage";var i=n.memo(a,function(e,n){var s=e.values,a=(0,t.__rest)(e,["values"]),i=n.values,r=(0,t.__rest)(n,["values"]);return(0,o.shallowEqual)(i,s)&&(0,o.shallowEqual)(a,r)});i.displayName="MemoizedFormattedMessage",e.s(["default",0,i])},335451,366541,e=>{"use strict";var t=e.i(351623),n=e.i(344480);e.i(975473);let o={},s=t.gql`
    fragment ConnectorContextReplInfo on Repl {
  id
  title
  iconUrl
  url
  timeCreated
  user {
    id
    username
    fullName
    image
  }
}
    `,a=t.gql`
    fragment ConnectorContextConnectionInfo on OintConnection {
  connectionId
  connectorName
  displayName
  iconPath
  status
  type
  environment
  webhookProvider
  repls {
    ...ConnectorContextReplInfo
  }
  predefinedProvider {
    id
    displayName
    description
    baseUrl
    iconPath
  }
}
    ${s}`,i=t.gql`
    fragment ConnectorContext on CurrentUserConnectorContext {
  openIntClientToken
  connectorWhitelist
  connections {
    ...ConnectorContextConnectionInfo
  }
  connectorConfigs {
    id
    type
    connectorName
    displayName
    description
    iconPath
    webhookEvents {
      name
      model
      description
    }
  }
}
    ${a}`,r=t.gql`
    fragment OrgConnectorContext on OrgConnectorContext {
  openIntClientToken
  connectorWhitelist
  connections {
    ...ConnectorContextConnectionInfo
  }
  connectorConfigs {
    id
    type
    connectorName
    displayName
    description
    iconPath
    webhookEvents {
      name
      model
      description
    }
  }
}
    ${a}`,l=t.gql`
    query GetConnectorContext {
  currentUser {
    ... on CurrentUser {
      id
      isSubscribed
      connectorContext {
        ...ConnectorContext
      }
    }
  }
}
    ${i}`,c=t.gql`
    query GetConnectorContextByOrg($orgId: String!) {
  currentUser {
    ... on CurrentUser {
      id
      isSubscribed
      org(orgId: $orgId) {
        __typename
        ... on Org {
          id
          connectorContext {
            ...OrgConnectorContext
          }
        }
        ... on Error {
          __typename
          message
        }
      }
    }
  }
}
    ${r}`;e.s(["ConnectorContextConnectionInfoFragmentDoc",0,a,"ConnectorContextFragmentDoc",0,i,"ConnectorContextReplInfoFragmentDoc",0,s,"GetConnectorContextByOrgDocument",0,c,"GetConnectorContextDocument",0,l,"OrgConnectorContextFragmentDoc",0,r,"useGetConnectorContextByOrgQuery",0,function(e){let t={...o,...e};return n.useQuery(c,t)},"useGetConnectorContextQuery",0,function(e){let t={...o,...e};return n.useQuery(l,t)}],366541);var d=e.i(299020);let u={},p=t.gql`
    query UserConnectorsPage {
  currentUser {
    id
    __typename
    isSubscribed
    connectorContext {
      __typename
      ...ConnectorContext
      ... on Error {
        message
      }
    }
  }
}
    ${i}`,m=t.gql`
    mutation CreateConnection($input: CreateConnectionInput!) {
  createConnection(input: $input) {
    ... on CreateConnection {
      connectionId
    }
    ... on Error {
      message
    }
  }
}
    `,g=t.gql`
    mutation DeleteConnection($input: DeleteConnectionInput!) {
  deleteConnection(input: $input) {
    ... on DeleteConnection {
      success
    }
  }
}
    `,C=t.gql`
    mutation RequestNewConnector($input: RequestNewConnectorInput!) {
  requestNewConnector(input: $input) {
    ... on RequestNewConnectorResult {
      success
    }
  }
}
    `;e.s(["UserConnectorsPageDocument",0,p,"useCreateConnectionMutation",0,function(e){let t={...u,...e};return d.useMutation(m,t)},"useDeleteConnectionMutation",0,function(e){let t={...u,...e};return d.useMutation(g,t)},"useRequestNewConnectorMutation",0,function(e){let t={...u,...e};return d.useMutation(C,t)},"useUserConnectorsPageQuery",0,function(e){let t={...u,...e};return n.useQuery(p,t)}],335451)},829706,e=>{"use strict";var t=e.i(276385),n=e.i(917736),o=e.i(882848),s=e.i(995691),a=e.i(146432),i=e.i(480028);let r=new Set(["FIGMA","CUSTOM_MCP"]),l=new Set(["BITBUCKET_SOURCE_CONTROL","GITHUB_SOURCE_CONTROL","GITLAB_SOURCE_CONTROL"]),c=new Set(["STRIPE"]),d=new Set(["disconnected","error"]),u=new Set(["YOUTUBE"]),p=[{id:"replit-database",name:"Replit Database",type:"PostgreSQL",icon:(0,t.jsx)(n.default,{size:16,color:i.tokens.blueStronger}),link:"https://docs.replit.com/cloud-services/storage-and-databases/sql-database",pane:{type:"neon"}},{id:"replit-app-storage",name:"Replit App Storage",type:"Object Storage",icon:(0,t.jsx)(a.default,{size:16,color:i.tokens.greenStronger}),link:"https://docs.replit.com/cloud-services/storage-and-databases/object-storage",pane:{type:"objectStorage"}},{id:"replit-auth",name:"Replit Auth",type:"Authentication",icon:(0,t.jsx)(s.default,{size:16,color:i.tokens.orangeStronger}),link:"https://docs.replit.com/replit-workspace/replit-auth#replit-auth",pane:{type:"replitAuth"}},{id:"replit-domains",name:"Replit Domains",type:"Domains",icon:(0,t.jsx)(o.default,{size:16,color:i.tokens.tealStronger}),link:"https://docs.replit.com/cloud-services/deployments/domain-purchasing",pane:{type:"deployments"}}];e.s(["APP_SCOPED_CONNECTORS",0,c,"CONNECTOR_DESCRIPTIONS",0,{AGENTMAIL:"Send, receive, and reply to emails using the AgentMail email inbox API.",AMPLITUDE:"Query analytics data, manage event taxonomy, and trigger project runs in Amplitude",ASHBY:"Access job postings, candidates, and applications from your Ashby ATS",ASANA:"Read tasks and project data from Asana workspaces",SPROUTSOCIAL:"Manage social media profiles, posts, messages, and cases from Sprout Social",BITBUCKET:"Access Bitbucket repositories, users, and organizations from Replit",BITBUCKET_SOURCE_CONTROL:"Sync code to Bitbucket repositories from your Replit apps",GITHUB_SOURCE_CONTROL:"Sync code to GitHub repositories from your Replit apps",GITLAB_SOURCE_CONTROL:"Sync code to GitLab projects from your Replit apps",DATABRICKS_M2M:"Execute SQL queries and manage data workflows in Databricks using a service account",BIGQUERY:"Execute SQL queries on Google BigQuery datasets from your Replit apps",BOX:"Access Box files and folders from Replit",CALENDLY:"View Calendly events and event types",CONFLUENCE:"Read users and groups, create and edit content in Confluence spaces",CLICKUP:"Access tasks, projects, and workflows in ClickUp",DATABRICKS:"Execute SQL queries and manage data workflows in Databricks",DISCORD:"Access Discord guild information and user profiles",DROPBOX:"Access Dropbox files, content, and metadata",ELEVENLABS:"AI voice generation and text-to-speech",HEX:"Run data notebooks, manage projects, and trigger Hex project runs via API",OPENAI:"Access your own OpenAI API key instead of default Replit-managed AI integrations",FACEBOOK:"View Facebook profiles, posts, photos, and manage pages",GITHUB:"Access GitHub repositories, users, and organizations from your Replit apps",GOOGLE_CALENDAR:"Read and write Google Calendar events and settings",GOOGLE_DOCS:"Create, read, and edit Google Docs",GOOGLE_DRIVE:"Access and manage Google Drive files and folders",GOOGLE_MAIL:"Send, receive, and manage Gmail messages",GOOGLE_SHEET:"Read and write data in Google Sheets",GOOGLE_SLIDES:"Create, read, and edit Google Slides presentations",HUBSPOT:"Access HubSpot CRM objects, contacts, and deals from Replit",INSTAGRAM:"Manage Instagram business content, messages, and insights",JIRA:"View users and manage Jira work items and issues",LINEAR:"Create and manage Linear issues, comments, and schedules",MONDAY:"Access Monday.com boards and user information",MOBILE_MAPS:"Access mobile maps and locations from Replit",NOTION:"Read and write to Notion workspaces and pages",ONEDRIVE:"Access and manage OneDrive files and folders",OUTLOOK:"Send and receive emails, manage Outlook calendar events",PLAID:"Access Plaid connected bank accounts and transactions",POSTGRES:"Execute read-only SQL queries on PostgreSQL databases",RESEND:"Send transactional emails using the Resend API",REVENUECAT:"Monetize your mobile apps built on Replit",SALESFORCE:"Access Salesforce CRM data and perform operations via REST API",SEGMENT:"Manage Segment sources, destinations, and tracking plans via the Public API",SENDGRID:"Send transactional emails using the SendGrid API",SHAREPOINT:"Read, write, and manage SharePoint sites and documents",SLACK:"Send messages and interact with Slack workspaces",SLACK_AGENT:"Integrate Slack agent capabilities from Replit",SLACK_AGENT_BUILDER:"Build and manage custom Slack agents",STRIPE:"Connect to Stripe to enable seamless and secure payments for your apps",SNOWFLAKE:"Execute SQL queries on Snowflake data warehouses",SPOTIFY:"Access and manage Spotify playlists and libraries",TODOIST:"Read and write to your Todoist tasks and projects",TWILIO:"Send SMS messages and make voice calls using the Twilio API",YOUTUBE:"Upload and manage YouTube videos, channels, and analytics",ZENDESK:"Access Zendesk users and support tickets from Replit",FIGMA:"Allow Replit Agent to view and rapidly build your designs from Figma",CUSTOM_MCP:"Allows Replit Agent to access external MCP servers",ZOOM:"Access Zoom meetings, users, settings, and webinars with admin privileges",WORKATO:"Trigger Workato recipes and call Workato APIs",X:"Access X posts, users, and search using the X API v2 with pay-per-usage pricing",MICROSOFT_FABRIC:"Access Microsoft Fabric workspaces and resources"},"DISCONNECTED_STATUSES",0,d,"MCP_CONNECTORS",0,r,"REPLIT_MANAGED_SERVICES",0,p,"VERSION_CONTROL_CONNECTORS",0,l,"buildConnectionManagementUrl",0,function(e,t,n){let o=`/integrations/${e.toLowerCase()}/apps/${t}`;return n?`/t/${n}${o}`:o},"isAppScopedConnector",0,e=>c.has(e),"isConnectionHealthy",0,e=>!d.has(e??""),"isHiddenUnlessConnected",0,e=>u.has(e),"isMCPConnector",0,e=>r.has(e),"toConnectorName",0,function(e){if(!e)return null;let t=e.toUpperCase();return/^[A-Z][A-Z0-9_]*$/.test(t)?t:null}])},246549,e=>{"use strict";var t=e.i(389959),n=e.i(335451),o=e.i(366541),s=e.i(829706),a=e.i(151027);let i={};e.s(["useConnectors",0,function(e){let r=e?.skip??!1,{orgId:l}=(0,a.useCurrentUserStoredOrgContext)(),c=!!l,{data:d,loading:u,error:p,refetch:m}=(0,o.useGetConnectorContextQuery)({skip:r||c,context:i}),{data:g,loading:C,error:f,refetch:y}=(0,o.useGetConnectorContextByOrgQuery)({variables:{orgId:l??""},skip:r||!c,context:i}),v=d?.currentUser?.__typename==="CurrentUser"?d?.currentUser?.connectorContext:null,h=g?.currentUser?.__typename==="CurrentUser"&&g?.currentUser?.org?.__typename==="Org"?g?.currentUser?.org?.connectorContext:null,S=c?h:v,b=c?f:p,x=c?C:u,E=c?y:m,[O,{loading:R}]=(0,n.useCreateConnectionMutation)(),_=(0,t.useCallback)(async e=>O({...e,refetchQueries:c?[{query:o.GetConnectorContextByOrgDocument,variables:{orgId:l??""}}]:[{query:o.GetConnectorContextDocument}]}),[O,c,l]),w=S&&(c?"OrgConnectorContext"===S.__typename:"CurrentUserConnectorContext"===S.__typename),A=c?g?.currentUser?.__typename==="CurrentUser"&&g.currentUser.isSubscribed:d?.currentUser?.__typename==="CurrentUser"&&d.currentUser.isSubscribed,P=(0,t.useMemo)(()=>{if(!w||"CurrentUserConnectorContext"!==S.__typename&&"OrgConnectorContext"!==S.__typename)return[];let e=[],t=S.connectorWhitelist??[],n=S.connections??[],o=S.connectorConfigs??[],a=n.filter(e=>(t.includes(e.connectorName)||s.MCP_CONNECTORS.has(e.connectorName))&&!s.APP_SCOPED_CONNECTORS.has(e.connectorName)),i=new Set,r=a.filter(e=>s.MCP_CONNECTORS.has(e.connectorName)?(i.add(e.connectorName),!0):!i.has(e.connectorName)&&(i.add(e.connectorName),!0)),l=new Map;o.forEach(e=>{e.connectorName&&e.webhookEvents&&e.webhookEvents.length>0&&l.set(e.connectorName,e.webhookEvents)});let c=o.filter(e=>e.connectorName&&t.includes(e.connectorName)&&!i.has(e.connectorName)&&"CUSTOM_MCP"!==e.connectorName);return r.forEach(t=>{e.push({id:t.connectionId,displayName:t.displayName,iconPath:t.iconPath,connectorName:t.connectorName,connectorType:"connection",type:t.type,webhookEvents:l.get(t.connectorName)})}),c.forEach(t=>{t.connectorName&&e.push({id:t.id,displayName:t.displayName??"Untitled",iconPath:t.iconPath,connectorName:t.connectorName,connectorType:"connectorConfig",type:t.type,webhookEvents:l.get(t.connectorName)})}),e},[w,S]);return b||!w||"CurrentUserConnectorContext"!==S.__typename&&"OrgConnectorContext"!==S.__typename?{token:null,connections:[],connectorConfigs:[],connectorWhitelist:[],slashCommandConnectorItems:[],createConnection:_,loading:x,createConnectionLoading:R,error:b,refetch:E,isSubscribed:A??!1,isOrgContext:c}:{token:S.openIntClientToken,connections:S.connections??[],connectorConfigs:S.connectorConfigs??[],connectorWhitelist:S.connectorWhitelist??[],slashCommandConnectorItems:P,createConnection:_,loading:x,createConnectionLoading:R,error:b,refetch:E,isSubscribed:A??!1,isOrgContext:c}}])},790281,e=>{e.v({background:"Switch-module__C40utW__background",button:"Switch-module__C40utW__button",label:"Switch-module__C40utW__label",svg:"Switch-module__C40utW__svg"})},327391,e=>{"use strict";e.i(711706);var t=e.i(276385),n=e.i(389959),o=e.i(497953),s=e.i(99906),a=e.i(138715),i=e.i(104394),r=e.i(330666),l=e.i(480028),c=e.i(8047),d=e.i(61732),u=e.i(790281);let p=d.SpecializedView.label;e.s(["Switch",0,({colorway:e="primary",dataCy:d,size:m="default",fillColor:g,focusRingColor:C,...f})=>{let y=l.colormap[e],v=(0,n.useRef)(null),h=(0,o.useToggleState)(f),{inputProps:S}=function(e,t,n){let{labelProps:o,inputProps:s,isSelected:a,isPressed:r,isDisabled:l,isReadOnly:c}=(0,i.useToggle)(e,t,n);return{labelProps:o,inputProps:{...s,role:"switch",checked:a},isSelected:a,isPressed:r,isDisabled:l,isReadOnly:c}}(f,h,v),{focusProps:b,isFocusVisible:x}=(0,s.useFocusRing)(f),{hoverProps:E,isHovered:O}=(0,a.useHover)(f),{isSelected:R}=h,_=f.isDisabled||!1,w=f.isReadOnly||!1,A=n.Children.count(f.children)>0;void 0!==f["aria-label"]||f["aria-labelledby"];let P="small"===m,I=P?26:38,N=P?16:24,T=P?8:12,D=P?12:16,k=I-1,M=N-1,U=I+2,F=N+2,L=T+1,B=(0,t.jsxs)("svg",{"aria-hidden":"true",...E,width:I,height:N,viewBox:`0 0 ${I} ${N}`,fill:"none",xmlns:"http://www.w3.org/2000/svg",overflow:x?"visible":"hidden",style:{cursor:_||w?"auto":"pointer",opacity:_?.4:1},className:u.default.svg,children:[(0,t.jsx)("rect",{x:"0",y:"0",width:I,height:N,rx:T,fill:g??(R?_||w?y.dimmer:y.default:l.tokens.interactiveBorder),className:u.default.background}),(0,t.jsx)("rect",{x:R?P?12:18:P?2:4,y:P?2:4,width:D,height:D,rx:P?6:8,fill:l.tokens.white,className:u.default.button}),(0,t.jsx)("rect",{x:"0.5",y:"0.5",width:k,height:M,rx:T,stroke:!O||_||w?"transparent":R?y.strongest:l.tokens.interactiveBorderHover,"data-switch-outline":!0}),(0,t.jsx)("rect",{x:"-1",y:"-1",stroke:x?C??(R?y.strongest:y.default):"transparent",width:U,height:F,rx:L,strokeWidth:"2"})]});return A?(0,t.jsxs)(p,{clsx:u.default.label,"data-cy":d,children:[(0,t.jsx)(r.VisuallyHidden,{children:(0,t.jsx)("input",{...S,...b,ref:v})}),B,(0,t.jsx)(c.Text,{multiline:!1,variant:P?"small":"text",children:f.children})]}):(0,t.jsxs)(p,{clsx:u.default.label,"data-cy":d,children:[(0,t.jsx)(r.VisuallyHidden,{children:(0,t.jsx)("input",{...S,...b,ref:v})}),B]})}],327391)},190545,e=>{"use strict";var t=e.i(276385),n=e.i(389959),o=e.i(593583),s=e.i(379778);let a=(0,n.forwardRef)(function({dataCy:e,...n},a){return(0,t.jsx)(o.Form,{...(0,s.useView)(n),ref:a,"data-cy":e})});e.s(["Form",0,a])},33583,e=>{"use strict";var t=e.i(276385),n=e.i(389959),o=e.i(785240),s=e.i(932200),a=e.i(8047),i=e.i(61732);let r=(0,n.forwardRef)(function({variant:e="small",className:n,color:r,height:l,maxLines:c,multiline:d,dataCy:u,children:p,...m},g){let[{elementType:C,...f},y]=(0,s.useContextProps)(m,g,o.LabelContext);return(0,t.jsx)(a.Text,{variant:e,className:n,color:r,height:l,maxLines:c,multiline:d,dataCy:u,children:(0,t.jsx)(i.SpecializedView.label,{...f,ref:y,children:p})})});e.s(["Label",0,r])},133489,e=>{e.v({fieldError:"FieldError-module__85IVaW__fieldError"})},480890,e=>{"use strict";var t=e.i(276385),n=e.i(389959),o=e.i(230440),s=e.i(8047),a=e.i(480028),i=e.i(133489);let r=(0,n.forwardRef)(function({dataCy:e,...n},s){return(0,t.jsx)(o.FieldError,{...n,"data-cy":e,clsx:i.default.fieldError,ref:s})});e.s(["FieldError",0,r,"FieldErrorText",0,function({children:e}){return(0,t.jsx)(s.Text,{variant:"small",style:{color:a.tokens.accentNegativeDefault},children:e})}])},220511,e=>{"use strict";var t=e.i(133608),n=e.i(495258),o=e.i(389959);e.s(["useSingleSelectListState",0,function(e){var s;let[a,i]=(0,n.useControlledState)(e.selectedKey,null!=(s=e.defaultSelectedKey)?s:null,e.onSelectionChange),r=(0,o.useMemo)(()=>null!=a?[a]:[],[a]),{collection:l,disabledKeys:c,selectionManager:d}=(0,t.useListState)({...e,selectionMode:"single",disallowEmptySelection:!0,allowDuplicateSelectionEvents:!0,selectedKeys:r,onSelectionChange:t=>{var n;if("all"===t)return;let o=null!=(n=t.values().next().value)?n:null;o===a&&e.onSelectionChange&&e.onSelectionChange(o),i(o)}}),u=null!=a?l.getItem(a):null;return{collection:l,disabledKeys:c,selectionManager:d,selectedKey:a,setSelectedKey:i,selectedItem:u}}])},483659,e=>{e.v({popover:"Select-module__EU3nDq__popover",select:"Select-module__EU3nDq__select",value:"Select-module__EU3nDq__value"})},19322,178339,e=>{"use strict";e.i(711706);var t=e.i(276385),n=e.i(389959),o=e.i(969407),s=e.i(255615),a=e.i(932200),i=e.i(230440),r=e.i(593583),l=e.i(2800),c=e.i(785240),d=e.i(654647),u=e.i(443893),p=e.i(413309),m=e.i(248033),g=e.i(99906),C=e.i(716768),f=e.i(624071),y=e.i(780673),v=e.i(352019),h=e.i(560568),S=e.i(651732),b=e.i(572632),x=e.i(929702),E=e.i(245237),O=e.i(269774);let R=new WeakMap;var _=e.i(277529),w=e.i(205381),A=e.i(330666);function P(e){var t;let{state:o,triggerRef:s,label:a,name:i,isDisabled:r}=e,l=(0,n.useRef)(null),{containerProps:c,selectProps:d}=function(e,t,n){var o;let s=R.get(t)||{},{autoComplete:a,name:i=s.name,isDisabled:r=s.isDisabled}=e,{validationBehavior:l,isRequired:c}=s,{visuallyHiddenProps:d}=(0,A.useVisuallyHidden)();return(0,_.useFormReset)(e.selectRef,t.selectedKey,t.setSelectedKey),(0,w.useFormValidation)({validationBehavior:l,focus:()=>{var e;return null==(e=n.current)?void 0:e.focus()}},t,e.selectRef),{containerProps:{...d,"aria-hidden":!0,"data-react-aria-prevent-focus":!0,"data-a11y-ignore":"aria-hidden-focus"},inputProps:{style:{display:"none"}},selectProps:{tabIndex:-1,autoComplete:a,disabled:r,required:"native"===l&&c,name:i,value:null!=(o=t.selectedKey)?o:void 0,onChange:e=>t.setSelectedKey(e.target.value)}}}({...e,selectRef:l},o,s);return o.collection.size<=300?n.default.createElement("div",{...c,"data-testid":"hidden-select-container"},n.default.createElement("label",null,a,n.default.createElement("select",{...d,ref:l},n.default.createElement("option",null),[...o.collection.getKeys()].map(e=>{let t=o.collection.getItem(e);if(t&&"item"===t.type)return n.default.createElement("option",{key:t.key,value:t.key},t.textValue)})))):i?n.default.createElement("input",{type:"hidden",autoComplete:d.autoComplete,name:i,disabled:r,value:null!=(t=o.selectedKey)?t:""}):null}var I=e.i(278052),N=e.i(509124),T=e.i(486597),D=e.i(220511),k=e.i(510032),M=e.i(551615);let U=(0,n.createContext)(null),F=(0,n.createContext)(null),L=(0,n.forwardRef)(function(e,t){[e,t]=(0,a.useContextProps)(e,t,U);let{children:o,isDisabled:s=!1,isInvalid:i=!1,isRequired:r=!1}=e,l=(0,n.useMemo)(()=>"function"==typeof o?o({isOpen:!1,isDisabled:s,isInvalid:i,isRequired:r,isFocused:!1,isFocusVisible:!1,defaultChildren:null}):o,[o,s,i,r]);return n.default.createElement(k.CollectionBuilder,{content:l},o=>n.default.createElement(B,{props:e,collection:o,selectRef:t}))});function B({props:e,selectRef:t,collection:o}){var l,_;let{validationBehavior:w}=(0,a.useSlottedContext)(r.FormContext)||{},A=null!=(_=null!=(l=e.validationBehavior)?l:w)?_:"native",I=function(e){let t=(0,T.useOverlayTriggerState)(e),[o,s]=(0,n.useState)(null),a=(0,D.useSingleSelectListState)({...e,onSelectionChange:n=>{null!=e.onSelectionChange&&e.onSelectionChange(n),t.close(),i.commitValidation()}}),i=(0,N.useFormValidationState)({...e,value:a.selectedKey}),[r,l]=(0,n.useState)(!1);return{...i,...a,...t,focusStrategy:o,open(e=null){0!==a.collection.size&&(s(e),t.open())},toggle(e=null){0!==a.collection.size&&(s(e),t.toggle())},isFocused:r,setFocused:l}}({...e,collection:o,children:void 0,validationBehavior:A}),{isFocusVisible:k,focusProps:L}=(0,g.useFocusRing)({within:!0}),j=(0,n.useRef)(null),[G,q]=(0,a.useSlot)(!e["aria-label"]&&!e["aria-labelledby"]),{labelProps:V,triggerProps:$,valueProps:H,menuProps:W,descriptionProps:Q,errorMessageProps:z,...Y}=function(e,t,o){let{keyboardDelegate:s,isDisabled:a,isRequired:i,name:r,validationBehavior:l="aria"}=e,c=(0,x.useCollator)({usage:"search",sensitivity:"base"}),d=(0,n.useMemo)(()=>s||new(0,h.ListKeyboardDelegate)(t.collection,t.disabledKeys,o,c),[s,t.collection,t.disabledKeys,c]),{menuTriggerProps:u,menuProps:p}=(0,O.useMenuTrigger)({isDisabled:a,type:"listbox"},t,o),{typeSelectProps:m}=(0,S.useTypeSelect)({keyboardDelegate:d,selectionManager:t.selectionManager,onTypeSelect(e){t.setSelectedKey(e)}}),{isInvalid:g,validationErrors:_,validationDetails:w}=t.displayValidation,{labelProps:A,fieldProps:P,descriptionProps:I,errorMessageProps:N}=(0,E.useField)({...e,labelElementType:"span",isInvalid:g,errorMessage:e.errorMessage||_});m.onKeyDown=m.onKeyDownCapture,delete m.onKeyDownCapture;let T=(0,C.filterDOMProps)(e,{labelable:!0}),D=(0,f.mergeProps)(m,u,P),k=(0,y.useId)();return R.set(t,{isDisabled:a,isRequired:i,name:r,validationBehavior:l}),{labelProps:{...A,onClick:()=>{if(!e.isDisabled){var t;null==(t=o.current)||t.focus(),(0,b.setInteractionModality)("keyboard")}}},triggerProps:(0,f.mergeProps)(T,{...D,isDisabled:a,onKeyDown:(0,v.chain)(D.onKeyDown,e=>{var n,o,s,a;switch(e.key){case"ArrowLeft":{e.preventDefault();let s=null!=t.selectedKey?null==(n=d.getKeyAbove)?void 0:n.call(d,t.selectedKey):null==(o=d.getFirstKey)?void 0:o.call(d);s&&t.setSelectedKey(s);break}case"ArrowRight":{e.preventDefault();let n=null!=t.selectedKey?null==(s=d.getKeyBelow)?void 0:s.call(d,t.selectedKey):null==(a=d.getFirstKey)?void 0:a.call(d);n&&t.setSelectedKey(n)}}},e.onKeyDown),onKeyUp:e.onKeyUp,"aria-labelledby":[k,D["aria-labelledby"],D["aria-label"]&&!D["aria-labelledby"]?D.id:null].filter(Boolean).join(" "),onFocus(n){t.isFocused||(e.onFocus&&e.onFocus(n),e.onFocusChange&&e.onFocusChange(!0),t.setFocused(!0))},onBlur(n){t.isOpen||(e.onBlur&&e.onBlur(n),e.onFocusChange&&e.onFocusChange(!1),t.setFocused(!1))}}),valueProps:{id:k},menuProps:{...p,autoFocus:t.focusStrategy||!0,shouldSelectOnPressUp:!0,shouldFocusOnHover:!0,disallowEmptySelection:!0,linkBehavior:"selection",onBlur:n=>{n.currentTarget.contains(n.relatedTarget)||(e.onBlur&&e.onBlur(n),e.onFocusChange&&e.onFocusChange(!1),t.setFocused(!1))},"aria-labelledby":[P["aria-labelledby"],D["aria-label"]&&!P["aria-labelledby"]?D.id:null].filter(Boolean).join(" ")},descriptionProps:I,errorMessageProps:N,isInvalid:g,validationErrors:_,validationDetails:w}}({...(0,a.removeDataAttributes)(e),label:q,validationBehavior:A},I,j),[Z,X]=(0,n.useState)(null),J=(0,n.useCallback)(()=>{j.current&&X(j.current.offsetWidth+"px")},[j]);(0,M.useResizeObserver)({ref:j,onResize:J});let ee=(0,n.useMemo)(()=>({isOpen:I.isOpen,isFocused:I.isFocused,isFocusVisible:k,isDisabled:e.isDisabled||!1,isInvalid:Y.isInvalid||!1,isRequired:e.isRequired||!1}),[I.isOpen,I.isFocused,k,e.isDisabled,Y.isInvalid,e.isRequired]),et=(0,a.useRenderProps)({...e,values:ee,defaultClassName:"react-aria-Select"}),en=(0,C.filterDOMProps)(e);delete en.id;let eo=(0,n.useRef)(null);return n.default.createElement(a.Provider,{values:[[U,e],[F,I],[K,H],[c.LabelContext,{...V,ref:G,elementType:"span"}],[s.ButtonContext,{...$,ref:j,isPressed:I.isOpen}],[u.OverlayTriggerStateContext,I],[p.PopoverContext,{trigger:"Select",triggerRef:j,scrollRef:eo,placement:"bottom start",style:{"--trigger-width":Z},"aria-labelledby":W["aria-labelledby"]}],[d.ListBoxContext,{...W,ref:eo}],[d.ListStateContext,I],[m.TextContext,{slots:{description:Q,errorMessage:z}}],[i.FieldErrorContext,Y]]},n.default.createElement("div",{...en,...et,...L,ref:t,slot:e.slot||void 0,"data-focused":I.isFocused||void 0,"data-focus-visible":k||void 0,"data-open":I.isOpen||void 0,"data-disabled":e.isDisabled||void 0,"data-invalid":Y.isInvalid||void 0,"data-required":e.isRequired||void 0}),n.default.createElement(P,{autoComplete:e.autoComplete,state:I,triggerRef:j,label:q,name:e.name,isDisabled:e.isDisabled}))}let K=(0,n.createContext)(null),j=(0,n.forwardRef)(function(e,t){var o,s,i,r,c,d;[e,t]=(0,a.useContextProps)(e,t,K);let u=(0,n.useContext)(F),{placeholder:p}=(0,a.useSlottedContext)(U),g=null!=u.selectedKey?u.collection.getItem(u.selectedKey):null,f=null==g?void 0:g.props.children;"function"==typeof f&&(f=f({isHovered:!1,isPressed:!1,isSelected:!1,isFocused:!1,isFocusVisible:!1,isDisabled:!1,selectionMode:"single",selectionBehavior:"toggle"}));let y=(0,I.useLocalizedStringFormatter)((d=l.default)&&d.__esModule?d.default:d,"react-aria-components"),v=(0,a.useRenderProps)({...e,defaultChildren:null!=(i=null!=f?f:p)?i:y.format("selectPlaceholder"),defaultClassName:"react-aria-SelectValue",values:{selectedItem:null!=(r=null==(o=u.selectedItem)?void 0:o.value)?r:null,selectedText:null!=(c=null==(s=u.selectedItem)?void 0:s.textValue)?c:null,isPlaceholder:!g}}),h=(0,C.filterDOMProps)(e);return n.default.createElement("span",{ref:t,...h,...v,"data-placeholder":!g||void 0},n.default.createElement(m.TextContext.Provider,{value:void 0},v.children))});e.s(["Select",0,L,"SelectValue",0,j],178339);var G=e.i(657929),q=e.i(406664),V=e.i(379778),$=e.i(480890),H=e.i(33583),W=e.i(585544),Q=e.i(773222),z=e.i(483659);let Y=function(){};e.s(["Select",0,function({label:e,children:n,dataCy:a,items:i,style:r,selectValue:l,...c}){let d=(0,o.useIsSSR)();Y({id:c.id,label:e,"aria-labelledby":c["aria-labelledby"],"aria-label":c["aria-label"]});let u=(0,V.useView)({grow:!0,shrink:!0,gap:4}),p=(0,q.useCreateInteractive)({}),m=(0,V.useView)({row:!0,gap:8,align:"center",px:8}),g=(0,V.useView)({row:!0,gap:8,align:"center"});return(0,t.jsxs)(L,{...c,clsx:[z.default.select,u.className],style:{...r,...u.style},"data-cy":a,children:[d?null:(0,t.jsxs)(t.Fragment,{children:[e?(0,t.jsx)(H.Label,{children:e}):null,(0,t.jsxs)(s.Button,{clsx:[m.className,...p.clsx],style:{...m.style,...p.style},children:[(0,t.jsx)(j,{clsx:[z.default.value,g.className],style:g.style,children:l}),(0,t.jsx)(G.default,{})]}),(0,t.jsx)(Q.RawPopover,{clsx:z.default.popover,background:"higher",children:(0,t.jsx)(W.ListBox,{items:i,children:n})})]}),(0,t.jsx)($.FieldError,{})]})}],19322)},845415,e=>{"use strict";var t=e.i(276385),n=e.i(389959),o=e.i(624071),s=e.i(756841),a=e.i(248033),i=e.i(932200),r=e.i(379778),l=e.i(8047);let c=(0,n.forwardRef)(function({dataCy:e,...n},o){return(0,t.jsx)(s.TextField,{...(0,r.useView)({gap:4}),...n,"data-cy":e,ref:o})}),d=(0,n.forwardRef)(function({variant:e="small",color:n="dimmer",...s},r){let c=(0,i.useSlottedContext)(a.TextContext,"description");return(0,t.jsx)(l.Text,{...(0,o.mergeProps)(s,{variant:e,color:n},c),ref:r})});e.s(["TextField",0,c,"TextFieldDescription",0,d])},843400,e=>{e.v({modalContent:"EmbedModal-module__oAShma__modalContent",overlay:"EmbedModal-module__oAShma__overlay",overlayTopAligned:"EmbedModal-module__oAShma__overlayTopAligned"})},554370,e=>{"use strict";var t=e.i(276385),n=e.i(389959),o=e.i(486597),s=e.i(624071),a=e.i(342942),i=e.i(739261),r=e.i(969407),l=e.i(918542),c=e.i(691636),d=e.i(61732),u=e.i(843400);e.s(["EmbedModal",0,function({isOpen:e,onRequestClose:p,children:m,maxWidth:g=800,maxHeight:C,centered:f=!0,zIndex:y,className:v,portalContainer:h}){let S=(0,r.useIsSSR)(),b=(0,n.useRef)(null),x=(0,o.useOverlayTriggerState)({isOpen:e,onOpenChange:e=>{e||p()}}),{modalProps:E,underlayProps:O}=(0,l.useModalOverlay)({isDismissable:!0,isKeyboardDismissDisabled:!1,shouldCloseOnInteractOutside:e=>!(e.tagName.toLowerCase().includes("1password")||e.tagName.toLowerCase().includes("com-1password")||e.hasAttribute("data-op-target")||e.hasAttribute("data-op-id")||Array.from(e.attributes).some(e=>e.name.startsWith("data-1p-"))||e.className?.toString().includes("op-")||null!==e.closest('[class*="1password"]')||null!==e.closest('[class*="op-"]')||null!==e.closest("[data-op-target]"))},x,b),{dialogProps:R}=(0,i.useDialog)({"aria-label":"Embed content"},b);return((0,n.useEffect)(()=>{let t=t=>{"Escape"===t.key&&e&&p()};return document.addEventListener("keydown",t),()=>document.removeEventListener("keydown",t)},[e,p]),S||!e)?null:(0,t.jsx)(a.Overlay,{portalContainer:h??document.body,children:(0,t.jsx)("div",{...O,className:f?u.default.overlay:`${u.default.overlay} ${u.default.overlayTopAligned}`,style:{zIndex:y??c.DefaultModalZIndex},children:(0,t.jsx)("div",{...(0,s.mergeProps)(E,R),ref:b,className:`${u.default.modalContent} ${v||""}`,style:{maxWidth:g,maxHeight:C??"calc(100vh - 64px)"},children:(0,t.jsx)(d.View,{children:m})})})})}])}]);

//# debugId=e2914b93-8e09-6181-0d73-b5cfc1723b7b
//# sourceMappingURL=0lb3vdu.~~.as.js.map