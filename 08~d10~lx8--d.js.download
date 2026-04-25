;!function(){try { var e="undefined"!=typeof globalThis?globalThis:"undefined"!=typeof global?global:"undefined"!=typeof window?window:"undefined"!=typeof self?self:{},n=(new e.Error).stack;n&&((e._debugIds|| (e._debugIds={}))[n]="91481c17-300b-ad16-2f48-ef0ec6f924b2")}catch(e){}}();
(globalThis.TURBOPACK||(globalThis.TURBOPACK=[])).push(["object"==typeof document?document.currentScript:void 0,871752,e=>{"use strict";var t=e.i(324753),n=e.i(272391);function r(e,n){return(0,t.default)(e,{credentials:"same-origin",headers:{"Content-Type":"application/json",Accept:"application/json","X-Requested-With":"XMLHttpRequest"},method:"post",body:JSON.stringify(n)})}e.s(["postJson",0,function(e,t={}){var a,i;let o;return a=r(e,t),i=e,o=new n.default("Unknown http error"),Promise.resolve(a).then(async e=>{let t;if(e.ok)return e.json();let n=e.headers.get("content-type");if(n&&n.includes("application/json"))t=await e.json();else{let n=await e.text();try{t=JSON.parse(n)}catch(e){t={message:n}}}throw t.message&&(o.message=t.message),o.setExtras({url:i,responseBody:t,responseData:{status:e.status,statusText:e.statusText,redirected:e.redirected,type:e.type,url:e.url}}).setTag("httpError","true"),o})},"wrapPost",0,r])},845822,e=>{"use strict";e.s(["AGENT_USAGE_UNIT",0,"checkpoint","ASSISTANT_USAGE_UNIT",0,"edit request","AUTOSCALE_ESTIMATED_DAILY_COMPUTE_MINUTES",0,10,"CHEAPER_CORE_FLEXIBLE_SPEND_USD",0,20,"CORE_FLEXIBLE_SPEND_USD",0,25,"NUM_REPLS_IN_PAGE",0,10,"PRO_FLEXIBLE_SPEND_USD",0,100,"TEAMS_CREDITS_PER_YEARLY_SEAT_USD",0,480,"TEAMS_FLEXIBLE_SPEND_PER_MONTHLY_SEAT_USD",0,40,"defaultAutoscaleDeploymentCostDetails",0,{computeUnitsPerCpu:18,computeUnitsPerRam:2,costPerComputeUnitUsd:32e-7,fixedCostPerMonth:"1"},"defaultAzureContainerAppDeploymentCostDetails",0,{"aca-1-2":{costPerHour:.2,costPerMonth:"144"},"aca-2-4":{costPerHour:.3,costPerMonth:"216"},"aca-4-8":{costPerHour:.5,costPerMonth:"360"}},"defaultAzureVmDeploymentCostDetails",0,{Standard_E2_v5:{costPerHour:.2,costPerMonth:"144"},Standard_E4_v5:{costPerHour:.4,costPerMonth:"288"},Standard_E8_v5:{costPerHour:.7,costPerMonth:"504"}},"defaultRvmDeploymentCostDetails",0,{"e2-micro":{costPerHour:.014,costPerMonth:"10"},"e2-small":{costPerHour:.028,costPerMonth:"20"},"e2-medium":{costPerHour:.042,costPerMonth:"30"},"n1-custom-1-4096":{costPerHour:.055,costPerMonth:"40"},"e2-standard-2":{costPerHour:.11,costPerMonth:"80"},"e2-standard-4":{costPerHour:.22,costPerMonth:"160"},"c3d-standard-8":{costPerHour:.44,costPerMonth:"320"},"c3d-standard-16":{costPerHour:.88,costPerMonth:"640"}},"defaultScheduledDeploymentCostDetails",0,{costPerComputeUnitUsd:32e-7,fixedCostPerMonth:"1",fixedConfigurationCostPerSec:"0.000070"},"defaultStaticDeploymentCostDetails",0,{outboundDataCostPerGib:"0.10"},"displayCost",0,(e,t=2)=>e.toLocaleString("en-US",{style:"currency",currency:"USD",maximumFractionDigits:15,minimumFractionDigits:t})])},450717,e=>{"use strict";e.i(329467),e.i(242917),e.i(839713),e.s([])},319801,e=>{"use strict";var t=e.i(351623);let n=t.gql`
    fragment ReplLinkRepl on Repl {
  id
  url
  nextPagePathname
}
    `;e.s(["ReplLinkReplFragmentDoc",0,n])},410458,e=>{"use strict";var t=e.i(908796),n=e.i(351623),r=e.i(344480);e.i(975473);let a={},i=n.gql`
    query CustomerSettings($orgId: String!) {
  currentUser {
    id
    org(orgId: $orgId) {
      ... on Org {
        id
        customer {
          ... on Customer {
            id
            subscriptionSummary {
              __typename
            }
            settings {
              requirePrivateDeployments
              requirePrivateDevUrls
              disablePasswordProtectedDeployments
              adminOnlyPasswordProtectedDeploymentsBypass
              banPublicApps
              banSourceCodeExport
              banAttachmentUploads
              adminOnlyPublicDeployments
              higherPowerModelDisabled
              modelfarmDisabled
              openrouterDisabled
              openaiDisabled
              anthropicDisabled
              geminiDisabled
              scimViewerUpgradeLink
              requireGitRemoteBeforeDeployment
              adminOnlyGitRemoteBeforeDeploymentBypass
              requirePrivateRemote
              adminOnlyPrivateRemoteBypass
              allowedGitProvider
              allowedGitRemoteTarget
              requireSecurityScanOnDeployment
              adminOnlySecurityScanOnDeploymentBypass
              disableImport
              disableIntegrations
              disableFrameworks
            }
          }
        }
      }
    }
  }
}
    `;var o=e.i(151027);e.s(["default",0,function(e){var n;let l,{orgRole:s}=(0,o.useCurrentUserStoredOrgContext)(),{data:u,loading:d,error:c}=(n={skip:!e,variables:{orgId:e}},l={...a,...n},r.useQuery(i,l));if(d||c)return{loading:d,error:c,requirePrivateDeployments:void 0,requirePrivateDevUrls:void 0,adminOnlyPublicDeployments:void 0,disablePasswordProtectedDeployments:void 0,adminOnlyPasswordProtectedDeploymentsBypass:void 0,banAttachmentUploads:void 0,requireGitRemoteBeforeDeployment:void 0,adminOnlyGitRemoteBeforeDeploymentBypass:void 0,requirePrivateRemote:void 0,adminOnlyPrivateRemoteBypass:void 0,allowedGitProvider:void 0,allowedGitRemoteTarget:void 0,requireSecurityScanOnDeployment:void 0,adminOnlySecurityScanOnDeploymentBypass:void 0,disableImport:void 0,disableIntegrations:void 0,disableFrameworks:void 0,higherPowerModelDisabled:void 0,modelfarmDisabled:void 0,openrouterDisabled:void 0,openaiDisabled:void 0,anthropicDisabled:void 0,geminiDisabled:void 0,scimViewerUpgradeLink:""};let m=u?.currentUser?.org,p=m?.__typename==="Org"?m.customer:void 0,f=p?.__typename==="Customer"?p.settings:void 0,g=p?.__typename==="Customer"&&p.subscriptionSummary?.__typename==="CustomerSubscriptionSummarySalesContract",y=f?.requirePrivateDeployments??!1,h=f?.requirePrivateDevUrls??!1,v=f?.disablePasswordProtectedDeployments??!1,b=f?.adminOnlyPasswordProtectedDeploymentsBypass??!1,D=f?.banPublicApps??!1,x=f?.banSourceCodeExport??!1,w=f?.banAttachmentUploads??!1,S=f?.adminOnlyPublicDeployments??!1,C=f?.higherPowerModelDisabled??!1,P=f?.modelfarmDisabled??null,_=!1;_=null!=P?P:!!g;let M=f?.openrouterDisabled??!1,T=f?.openaiDisabled??!1,E=f?.anthropicDisabled??!1,R=f?.geminiDisabled??!1,k=f?.scimViewerUpgradeLink??null,B=f?.requireGitRemoteBeforeDeployment??!1,A=f?.adminOnlyGitRemoteBeforeDeploymentBypass??!1,I=f?.requirePrivateRemote??!1,j=f?.adminOnlyPrivateRemoteBypass??!1,U=f?.allowedGitProvider??null,H=f?.allowedGitRemoteTarget??null,L=f?.requireSecurityScanOnDeployment??!1,O=f?.adminOnlySecurityScanOnDeploymentBypass??!1,N=f?.disableImport??!1,q=f?.disableIntegrations??!1,$=f?.disableFrameworks??!1;return{loading:d,error:c,requirePrivateDeployments:y,requirePrivateDevUrls:h,disablePasswordProtectedDeployments:v,adminOnlyPasswordProtectedDeploymentsBypass:b,banPublicApps:D,banSourceCodeExport:x,banAttachmentUploads:w,adminOnlyPublicDeployments:S,higherPowerModelDisabled:C,modelfarmDisabled:_,openrouterDisabled:M,openaiDisabled:T,anthropicDisabled:E,geminiDisabled:R,isAdmin:s&&s===t.SystemOrgGroupType.SystemAdmins,scimViewerUpgradeLink:k,requireGitRemoteBeforeDeployment:B,adminOnlyGitRemoteBeforeDeploymentBypass:A,requirePrivateRemote:I,adminOnlyPrivateRemoteBypass:j,allowedGitProvider:U,allowedGitRemoteTarget:H,requireSecurityScanOnDeployment:L,adminOnlySecurityScanOnDeploymentBypass:O,disableImport:N,disableIntegrations:q,disableFrameworks:$}}],410458)},272290,e=>{"use strict";var t=e.i(351623);let n=t.gql`
    fragment DeploymentLink on HostingDeployment {
  id
  replitAppSubdomain
  domains2 {
    id
    domain
    state
  }
  currentBuild {
    id
    provider
  }
}
    `;var r=e.i(319801);let a=t.gql`
    fragment BuildDebugSummary on HostingDebugSummary {
  id
  sessionId
  eventId
  type
}
    `,i=t.gql`
    fragment ReplDomain2 on Domain {
  id
  hosting_deployment_id
  domain
  state
}
    `,o=t.gql`
    fragment CustomDomain on Domain {
  ...ReplDomain2
}
    ${i}`,l=t.gql`
    fragment TargetHostingDeployment on HostingDeployment {
  id
  replitAppSubdomain
  timeCreated
  securityScanEnabled
  uptimeCheckEnabled
  agentInboxEnabled
  agentInboxConfig {
    position
    logoSrc
    bgColor
  }
  replitBadgeEnabled
  scheduledDeletionTime
  latestBuildStatus
  geography
}
    `,s=t.gql`
    fragment MachineConfiguration on HostingMachineConfiguration {
  id
  label
  vcpu
  memory
  slug
}
    `,u=t.gql`
    fragment HostingBuildArtifactFields on HostingBuildArtifact {
  id
  name
  type
  folderName
  services {
    id
    name
    paths
    hasRunCommand
  }
}
    `,d=t.gql`
    fragment CurrentBuild2 on HostingBuild {
  id
  description
  status
  hasDeployLogs
  suspendedReason
  timeCreated
  hasImageTag
  envVars {
    name
    value
  }
  debugSummary {
    ...BuildDebugSummary
  }
  repl {
    id
    slug
    apexProxy
    domains {
      ... on Domain {
        ...CustomDomain
      }
    }
    org {
      id
    }
    owner {
      ... on Team {
        id
        username
      }
      ... on User {
        id
        username
      }
    }
    hostingDeployment {
      ... on HostingDeployment {
        ...TargetHostingDeployment
        ...DeploymentLink
      }
    }
  }
  provider
  machineConfiguration {
    ...MachineConfiguration
  }
  maxMachineInstances
  machineJob {
    timezone
    crontab
  }
  user {
    id
    displayName
    username
    image
    fullName
  }
  isPrivate
  hasPrivatePassword
  rollbackSourceBuildId
  isStandby
  artifacts {
    ...HostingBuildArtifactFields
  }
}
    ${a}
${o}
${l}
${n}
${s}
${u}`,c=t.gql`
    fragment DeploymentStatus on HostingDeployment {
  id
  currentBuild {
    id
    status
    suspendedReason
    timeCreated
    user {
      id
      displayName
    }
    provider
  }
  inProgressBuild {
    id
  }
  latestBuildStatus
}
    `,m=t.gql`
    fragment DeploymentItem on HostingDeployment {
  id
  replitAppSubdomain
  domains2 {
    id
    domain
    state
  }
  repl {
    id
    title
    iconUrl
    config {
      isAgentStack
    }
    ...ReplLinkRepl
  }
  ...DeploymentLink
  ...DeploymentStatus
}
    ${r.ReplLinkReplFragmentDoc}
${n}
${c}`;e.s(["BuildDebugSummaryFragmentDoc",0,a,"CurrentBuild2FragmentDoc",0,d,"DeploymentItemFragmentDoc",0,m,"HostingBuildArtifactFieldsFragmentDoc",0,u,"MachineConfigurationFragmentDoc",0,s,"TargetHostingDeploymentFragmentDoc",0,l],272290)},614161,e=>{"use strict";var t=e.i(389959);e.s(["useGlobalListeners",0,function(){let e=(0,t.useRef)(new Map),n=(0,t.useCallback)((t,n,r,a)=>{let i=(null==a?void 0:a.once)?(...t)=>{e.current.delete(r),r(...t)}:r;e.current.set(r,{type:n,eventTarget:t,fn:i,options:a}),t.addEventListener(n,i,a)},[]),r=(0,t.useCallback)((t,n,r,a)=>{var i;let o=(null==(i=e.current.get(r))?void 0:i.fn)||r;t.removeEventListener(n,o,a),e.current.delete(r)},[]),a=(0,t.useCallback)(()=>{e.current.forEach((e,t)=>{r(e.eventTarget,e.type,t,e.options)})},[r]);return(0,t.useEffect)(()=>a,[a]),{addGlobalListener:n,removeGlobalListener:r,removeAllGlobalListeners:a}}])},142406,e=>{"use strict";var t=e.i(276385),n=e.i(269848),r=e.i(643484),a=e.i(8047),i=e.i(61732);e.s(["default",0,function({prompt:e,desc:o,confirmText:l,loading:s=!1,onCancel:u,onConfirm:d,danger:c,icon:m}){return(0,t.jsxs)(i.View,{gap:24,children:[(0,t.jsx)(a.Header,{level:3,variant:"headerDefault",children:e}),(0,t.jsx)(a.Text,{children:o}),(0,t.jsxs)(i.View,{row:!0,gap:12,justify:"end",children:[u?(0,t.jsx)(r.Button,{disabled:s,onClick:u,text:"Cancel"}):null,(0,t.jsx)(r.Button,{colorway:c?"negative":"primary",disabled:s,onClick:d,text:l||"Ok",iconLeft:s?(0,t.jsx)(n.default,{}):m})]})]})}])},365757,e=>{"use strict";var t=e.i(276385),n=e.i(595996);e.s(["default",0,function({alt:e,iconUrl:r,size:a,className:i}){return(0,t.jsx)(n.default,{size:a,iconUrl:r,className:i,alt:e})}])},316431,e=>{"use strict";var t=e.i(276385),n=e.i(389959),r=e.i(295798),a=e.i(585544),i=e.i(19322),o=e.i(8047),l=e.i(61732);e.s(["Select",0,function({id:e,items:s,"aria-label":u,initialSelectedItem:d,selectedItem:c,onChange:m,placeholder:p,dataCy:f,disabled:g,className:y}){let h,v=(0,r.default)(m),b=s.map(e=>({...e,id:e.title}));c?h=c.title:d&&(h=d.title);let D=d?d.title:void 0;return(0,t.jsx)(i.Select,{id:e,"aria-label":u,items:b,selectedKey:h,defaultSelectedKey:D,onSelectionChange:e=>{let t=s.find(t=>t.title===e);t&&v.current(t)},placeholder:p,dataCy:f,isDisabled:g,className:y,selectValue:e=>e.selectedItem?(0,t.jsxs)(l.View,{row:!0,grow:!0,shrink:!0,gap:8,align:"center",children:[e.selectedItem.icon?(0,n.cloneElement)(e.selectedItem.icon,{size:16}):null,(0,t.jsx)(o.Text,{multiline:!1,children:e.selectedItem.title})]}):(0,t.jsx)(l.View,{row:!0,grow:!0,shrink:!0,gap:8,align:"center",children:(0,t.jsx)(o.Text,{color:"dimmer",multiline:!1,children:p})}),children:e=>(0,t.jsx)(a.ListBoxItem,{id:e.title,label:e.title,description:e.subtitle,icon:e.icon,dataCy:e.dataCy},e.title)})}])},677302,e=>{e.v({input:"ComboBox-module__pAhpoG__input",item:"ComboBox-module__pAhpoG__item",listbox:"ComboBox-module__pAhpoG__listbox",popover:"ComboBox-module__pAhpoG__popover",trigger:"ComboBox-module__pAhpoG__trigger"})},760982,e=>{"use strict";var t=e.i(276385),n=e.i(389959),r=e.i(969407),a=e.i(336799),i=e.i(654647),o=e.i(167392),l=e.i(269848),s=e.i(295798),u=e.i(406664),d=e.i(379778),c=e.i(197649),m=e.i(480890),p=e.i(488299),f=e.i(528710),g=e.i(33583),y=e.i(773222),h=e.i(8047),v=e.i(61732),b=e.i(677302);let D=n.forwardRef(function({label:e,children:u,dataCy:c,isLoading:D,onLoadMore:x,emptyMessage:S,maxHeight:C,allowsEmptyCollection:P=!0,icon:_,triggerIcon:M,triggerButtonProps:T,...E},R){let k,B,A=(0,r.useIsSSR)(),I=(0,d.useView)({gap:4}),j=(0,d.useView)({gap:2,p:4}),U=(k=(0,s.default)(x),B=(0,n.useRef)(!0),(0,n.useCallback)(e=>{let t=e.currentTarget;t.scrollTop+t.clientHeight>=t.scrollHeight-400?B.current&&(B.current=!1,k.current?.()):B.current=!0},[k]));return w({id:E.id,label:e,"aria-labelledby":E["aria-labelledby"],"aria-label":E["aria-label"]}),(0,t.jsx)(a.ComboBox,{...E,clsx:I.className,style:{...E.style,...I.style},allowsEmptyCollection:P,"data-cy":c,children:A?null:(0,t.jsxs)(t.Fragment,{children:[e?(0,t.jsx)(g.Label,{children:e}):null,(0,t.jsxs)(v.View,{row:!0,align:"center",children:[(0,t.jsx)(f.DecoratedInput,{ref:R,iconLeft:_,clsx:b.default.input}),(0,t.jsx)(p.IconButton,{alt:"open",isTooltipOpen:!1,clsx:b.default.trigger,slot:T?.onClick?null:void 0,...T,children:M||(0,t.jsx)(o.default,{})})]}),(0,t.jsx)(m.FieldError,{}),(0,t.jsx)(y.RawPopover,{clsx:b.default.popover,UNSTABLE_portalContainer:E.portalContainer,children:(0,t.jsx)(i.ListBox,{clsx:[b.default.listbox,j.className],style:{...j.style,maxHeight:C},onScroll:U,renderEmptyState:()=>D?(0,t.jsx)(v.View,{p:16,row:!0,align:"center",justify:"center",children:(0,t.jsx)(l.default,{})}):(0,t.jsx)(v.View,{px:6,row:!0,align:"center",children:(0,t.jsx)(h.Text,{color:"dimmer",children:S??"No results"})}),children:u})})]})})}),x=(0,n.forwardRef)(function({label:e,dataCy:n,...r},a){let o=(0,u.useCreateInteractive)({variant:"nofill"});return(0,t.jsx)(i.ListBoxItem,{...r,ref:a,textValue:e,"data-cy":n,className:(0,c.default)(o.clsx,b.default.item),style:o.style,children:(0,t.jsx)(h.Text,{multiline:!1,children:e})})}),w=function(){};e.s(["ComboBox",0,D,"ComboBoxListBoxItem",0,x])},261348,e=>{"use strict";var t=e.i(370589);e.s(["format",()=>t.default])},936086,e=>{e.v({timestamp:"Timestamp-module__HBg5PW__timestamp"})},472499,587527,551095,e=>{"use strict";var t=e.i(276385),n=e.i(389959),r=e.i(813724),a=e.i(258783),i=e.i(110333),o=e.i(847240),l=e.i(389121);function s(e,t,n){(0,o.default)(2,arguments);var r=(0,i.default)(e,t)/a.millisecondsInHour;return(0,l.getRoundingMethod)(null==n?void 0:n.roundingMethod)(r)}function u(e,t,n){(0,o.default)(2,arguments);var r=(0,i.default)(e,t)/a.millisecondsInMinute;return(0,l.getRoundingMethod)(null==n?void 0:n.roundingMethod)(r)}e.s(["default",0,s],587527),e.s(["default",0,u],551095);var d=e.i(370589),c=e.i(154900),m=e.i(541793),p=e.i(161322),f=e.i(295798),g=e.i(406664),y=e.i(8047),h=e.i(244945),v=e.i(61732),b=e.i(936086);let D=new Date(0),x=v.SpecializedView.span,w=(0,m.atom)(!1),S=(0,m.atom)(!1);function C(e,t){let n=new Date(e);return Number.isNaN(n.getTime())?"a long time ago":t?n.toLocaleString(void 0,t):(0,d.default)(n,"h:mm bbb, MMM dd, yyyy")}function P({date:e,addSuffix:t=!0}){let n=new Date(e);if(Number.isNaN(n.getTime())||n<=D)return"a long time ago";let r=new Date;return 6e4>=Math.abs(r.getTime()-n.getTime())?"just now":(0,c.default)(n,r,{addSuffix:t})}function _({date:e}){let t=new Date(e);if(Number.isNaN(t.getTime())||t<=D)return"a long time ago";let n=Date.now()-t.getTime();if(6e4>=Math.abs(n))return"now";let r=n<0,a=Math.abs(n),i=Math.round(a/6e4);if(i<60)return r?`in ${i}m`:`${i}m ago`;let o=Math.round(a/36e5);if(o<24)return r?`in ${o}h`:`${o}h ago`;let l=Math.round(a/864e5);if(l<7)return r?`in ${l}d`:`${l}d ago`;if(30>Math.floor(a/864e5)){let e=Math.max(1,Math.round(a/6048e5));return r?`in ${e}w`:`${e}w ago`}let s=Math.max(1,Math.round(a/2592e6));if(s<12)return r?`in ${s}mo`:`${s}mo ago`;let u=Math.max(1,Math.round(a/31536e6));return r?`in ${u}y`:`${u}y ago`}function M({date:e}){let t=new Date(e),n=new Date;if(t<=n)return{type:"expired",value:"0m"};let a=(0,r.default)(t,n),i=s(t,n)%24,o=u(t,n);if(a>0)return{type:"countdown",value:`${a} day${1!==a?"s":""}`};let l=[];return i>0&&l.push(`${i}h`),(o>0||0===i)&&(o=0===i?Math.max(o%60,1):o%60,l.push(`${o}m`)),{type:"countdown",value:l.join(" ")}}e.s(["Timestamp",0,function({date:e,className:r,textColor:a="default",textVariant:i="text",dateFormat:o="relative",placement:l="bottom",live:s=!1,switchable:u=!1,absoluteFormat:d,textTransform:c="default"}){let[m,v]=(0,p.useAtom)(w),[D,T]=(0,p.useAtom)(S),E=(0,n.useRef)(null),R=(0,n.useRef)(null),k="shortstampRelative"===o,B="countdown"===o,A=!o||"relative"===o||"shortstampRelative"===o,I=k&&A?_:P,j=k&&A&&!B,U=B?M({date:e}).value:I({date:e});"first-letter-capitalized"!==c||B||(U=U.charAt(0).toUpperCase()+U.substring(1));let H=D?C(e,d):U;(0,n.useEffect)(()=>{D||T(!0)},[T,D]);let L=D&&("absolute"===o||u&&m),O=B&&"expired"===M({date:e}).type;!function(e,{disabled:t}){let r=(0,f.default)(e);(0,n.useEffect)(()=>{if(t)return;let e=null;return!function t(){e=setTimeout(()=>{r.current(),t()},1e4)}(),()=>{e&&clearTimeout(e)}},[t])}(()=>{if(E.current){let t=B?M({date:e}).value:I({date:e});"first-letter-capitalized"!==c||B||(t=t.charAt(0).toUpperCase()+t.substring(1)),E.current.innerText=t,j&&R.current&&R.current.setAttribute("aria-label",P({date:e}))}},{disabled:!s||L||O});let N=L?H:U,q=j?P({date:e}):U,$=(0,g.useCreateInteractive)({variant:"nofill"}),G=u?{onClick:()=>v(e=>!e),role:"switch",tabIndex:0,"aria-checked":L,onKeyDown:e=>{("Space"===e.code||"Enter"===e.code)&&(e.preventDefault(),v(e=>!e))}}:{},F=j&&!L?P({date:e}):void 0,V=(0,n.useRef)(null),z=(0,n.useCallback)(e=>{V.current?.(e),R.current=e},[]);return(0,t.jsx)(h.Tooltip,{tooltip:L?q:H,placement:l,children:(e,n)=>(V.current="function"==typeof n?n:null,(0,t.jsx)(x,{ref:z,...e,...G,"aria-label":F,clsx:[b.default.timestamp,u&&$.clsx],style:u?$.style:void 0,children:(0,t.jsx)(y.Text,{ref:E,className:r,color:a,variant:i,multiline:!1,children:N})}))})},"toAbsoluteDate",0,C,"toCountdownDate",0,M,"toRelativeDate",0,P],472499)},813724,42592,596038,e=>{"use strict";var t=e.i(337277),n=e.i(601150),r=e.i(847240);function a(e){(0,r.default)(1,arguments);var n=(0,t.default)(e);return n.setHours(0,0,0,0),n}function i(e,t){(0,r.default)(2,arguments);var i=a(e),o=a(t);return Math.round((i.getTime()-(0,n.default)(i)-(o.getTime()-(0,n.default)(o)))/864e5)}function o(e,t){var n=e.getFullYear()-t.getFullYear()||e.getMonth()-t.getMonth()||e.getDate()-t.getDate()||e.getHours()-t.getHours()||e.getMinutes()-t.getMinutes()||e.getSeconds()-t.getSeconds()||e.getMilliseconds()-t.getMilliseconds();return n<0?-1:n>0?1:n}e.s(["default",0,a],42592),e.s(["default",0,i],596038),e.s(["default",0,function(e,n){(0,r.default)(2,arguments);var a=(0,t.default)(e),l=(0,t.default)(n),s=o(a,l),u=Math.abs(i(a,l));a.setDate(a.getDate()-s*u);var d=Number(o(a,l)===-s),c=s*(u-d);return 0===c?0:c}],813724)},258783,e=>{"use strict";e.s(["millisecondsInHour",0,36e5,"millisecondsInMinute",0,6e4,"millisecondsInSecond",0,1e3])},58635,610412,724462,e=>{"use strict";var t=e.i(337277),n=e.i(847240);function r(e,t){if(null==e)throw TypeError("assign requires that input parameter not be null or undefined");for(var n in t)Object.prototype.hasOwnProperty.call(t,n)&&(e[n]=t[n]);return e}e.s(["default",0,function(e,r){(0,n.default)(2,arguments);var a=(0,t.default)(e),i=(0,t.default)(r),o=a.getTime()-i.getTime();return o<0?-1:o>0?1:o}],58635),e.s(["default",0,r],610412),e.s(["default",0,function(e){return r({},e)}],724462)},154900,e=>{"use strict";var t=e.i(38523),n=e.i(601150),r=e.i(58635),a=e.i(337277),i=e.i(724462),o=e.i(610412),l=e.i(847198),s=e.i(847240);e.s(["default",0,function(e,u,d){(0,s.default)(2,arguments);var c,m,p,f,g,y,h,v=(0,t.getDefaultOptions)(),b=null!=(c=null!=(m=null==d?void 0:d.locale)?m:v.locale)?c:l.default;if(!b.formatDistance)throw RangeError("locale must contain localize.formatDistance property");var D=(0,r.default)(e,u);if(isNaN(D))throw RangeError("Invalid time value");var x=(0,o.default)((0,i.default)(d),{addSuffix:!!(null==d?void 0:d.addSuffix),comparison:D});D>0?(f=(0,a.default)(u),g=(0,a.default)(e)):(f=(0,a.default)(e),g=(0,a.default)(u));var w=String(null!=(p=null==d?void 0:d.roundingMethod)?p:"round");if("floor"===w)y=Math.floor;else if("ceil"===w)y=Math.ceil;else if("round"===w)y=Math.round;else throw RangeError("roundingMethod must be 'floor', 'ceil' or 'round'");var S=g.getTime()-f.getTime(),C=S/6e4,P=(S-((0,n.default)(g)-(0,n.default)(f)))/6e4,_=null==d?void 0:d.unit;if("second"===(h=_?String(_):C<1?"second":C<60?"minute":C<1440?"hour":P<43200?"day":P<525600?"month":"year")){var M=y(S/1e3);return b.formatDistance("xSeconds",M,x)}if("minute"===h){var T=y(C);return b.formatDistance("xMinutes",T,x)}if("hour"===h){var E=y(C/60);return b.formatDistance("xHours",E,x)}if("day"===h){var R=y(P/1440);return b.formatDistance("xDays",R,x)}if("month"===h){var k=y(P/43200);return 12===k&&"month"!==_?b.formatDistance("xYears",1,x):b.formatDistance("xMonths",k,x)}else if("year"===h){var B=y(P/525600);return b.formatDistance("xYears",B,x)}throw RangeError("unit must be 'second', 'minute', 'hour', 'day', 'month' or 'year'")}])},110333,389121,e=>{"use strict";var t=e.i(337277),n=e.i(847240);e.s(["default",0,function(e,r){return(0,n.default)(2,arguments),(0,t.default)(e).getTime()-(0,t.default)(r).getTime()}],110333);var r={ceil:Math.ceil,round:Math.round,floor:Math.floor,trunc:function(e){return e<0?Math.ceil(e):Math.floor(e)}};e.s(["getRoundingMethod",0,function(e){return e?r[e]:r.trunc}],389121)},906026,e=>{"use strict";var t=e.i(813724);e.s(["differenceInDays",()=>t.default])},291211,309094,167847,e=>{"use strict";var t=e.i(914981),n=e.i(389959);function r(e){var t=e(),r=(0,n.useState)(t)[1];return(0,n.useEffect)(function(){var n=e();if(t===n)return e.onNextChange(r);r(n)},[t]),t}e.s(["useReactiveVar",0,r],309094);var a=e.i(935984),i=e.i(500396);let o={announcement:[{name:"learn-onboarding"},{name:"projects-overview-cta"},{name:"stack-create-cta"},{name:"stack-migration-cta"},{name:"youtube-in-the-ws"},{name:"cleanup-popover-dismissed"},{name:"profile2"},{name:"resources-upgrade-modal"},{name:"storage-announcement"},{name:"usage-based-billing-announcement-1-2024"},{name:"incident-20240219-action-required-banner"},{name:"starter-changes-announcement-aug-2024"},{name:"post-verification-educational-upsell"}],workspace:[{name:"repricing-announcement"},{name:"threads-2-announcement"},{name:"enveditorintro"},{name:"mobile-survey-banner-11042021"},{name:"codemirror-explorers-banner"},{name:"devtools-intro"},{name:"workspace-experience-task-completion-survey-nudge-06022022"},{name:"mobile-new-workspace-banner"},{name:"ghostwriter-trial-3-day-left-modal"},{name:"ghostwriter-trial-expired-modal"},{name:"workspace-always-on-user-reserved-deployments-announcement"},{name:"workspace-deployments-webview-banner"},{name:"desktop-app-nav-menu"},{name:"workspace-right-sidebar-cta"},{name:"workspace-deployment-pane-production-database-banner"},{name:"workspace-database-pane-toggle-tour"},{name:"max-autonomy-warning-acknowledged"},{name:"replit-auth-migration-nudge"},{name:"high-power-model-announcement"}],ssh:[{name:"workspace-ssh-connect-to-vscode-config-tour"}],"integrations-pane":[{name:"integrations-toast"}],"deployments-pane":[{name:"deployments-synced-secrets"},{name:"deployments-mobile-download"},{name:"deployment-analytics-dot"}],workspaceSurvey:[{name:"workspace-experience-task-completion-survey-06022022"}],home:[{name:"ghostwriter-chat-banner"},{name:"header-layout-tooltip"},{name:"home-page-modules-tooltip"}],teams:[{name:"create-model-solution"}],packager:[{name:"show_packager_about_tooltip"},{name:"show_packager_import_tooltip"}],plan_upgrade:[{name:"pro-onboarding-tour"}],unified_plans:[{name:"unified-plans-onboard"},{name:"unified-plans-welcome-to-core"},{name:"unified-plans-welcome-to-pro"},{name:"agent-4-launch-education-modal"}],replit_teams:[{name:"replit-teams-onboarding-tour"}],onboarding:[{name:"onboarding-seen"}]},l=(0,i.makeVar)({byContext:{},currentTutorial:{}});e.s(["default",0,l,"useActiveTutorial",0,function(){let{currentTutorial:{context:e,name:t}}=r(l);if(null!=e&&null!=t)return o[e].find(e=>e.name===t)},"useIsContextActive",0,function(e){return null!=r(l).byContext[e]}],167847);let s=()=>{l({byContext:{},currentTutorial:{}})};e.s(["default",0,function(e,i){let u=(0,t.useRouter)(),[d,{called:c}]=(0,a.useTourServiceDismissTourMutation)(),{finished:m,shouldDisplay:p,loading:f,checkTours:g,checked:y}=function(){let[e,t]=(0,n.useState)(null),[r,i]=(0,n.useState)(),[s,u]=(0,n.useState)(),[d]=(0,a.useTourServiceToursSeenLazyQuery)();return{finished:r,loading:s,shouldDisplay:!!e,checkTours:(0,n.useCallback)(async(e,n,r)=>{let a=o[e];if(!a)throw Error("expected a defined tour context");let s=a.map(e=>e.name),c=a.find(e=>e.name===n);if(!c)throw Error("expected a tour definition for this tour");u(!0);let{data:m}=await d({variables:{tours:s}}),p=!1;if(!m?.currentUser?.toursSeen)return;i(m.currentUser.toursSeen.some(e=>e.id===n&&e.seen));let f=l(),g=f.byContext[e];if(!r?.skipRegistration){for(let t of m.currentUser.toursSeen)if(t){if(g){if(p=n===g&&n===t.id&&!t?.seen)break}else if(t.id===n){(p=r?.registerEvenIfSeen||!t?.seen)&&(c?.onRegister&&c.onRegister(),l({...f,byContext:{...f.byContext,[e]:n},currentTutorial:null!=c.tooltip?{context:e,name:n}:f.currentTutorial}));break}}t(p),u(!1)}},[d]),checked:null!==e}}(),h=r(l);(0,n.useEffect)(()=>{!y&&h.byContext[e]&&h.byContext[e]===i&&g(e,i)},[h,g,y,e,i]);let v=(0,n.useCallback)(t=>g(e,i,t),[g,e,i]);return(0,n.useEffect)(()=>(u.events.on("routeChangeComplete",s),()=>{u.events.off("routeChangeComplete",s)}),[u,g]),{dismiss:(0,n.useCallback)(()=>{c||d({variables:{name:i}})},[d,c,i]),finished:c||m,loading:f,register:v,shouldDisplay:p&&!c}}],291211)}]);

//# debugId=91481c17-300b-ad16-2f48-ef0ec6f924b2
//# sourceMappingURL=0_c73wy1b.k9a.js.map