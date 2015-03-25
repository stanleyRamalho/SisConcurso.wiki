Bem vindos ao SisConcurso!
Imagem do modelo de processo de negócio: https://www.dropbox.com/s/njqk6zgs10z3nmf/BPMN-Inscri%C3%A7%C3%A3o-imagem-1.0.png?dl=0

Código da aplicação no formato BPMN:

<?xml version="1.0" encoding="UTF-8"?>
<model:definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:bonitaConnector="http://www.bonitasoft.org/studio/connector/definition/6.0" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" xmlns:di="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:di_1="http://www.omg.org/spec/DD/20100524/DI" xmlns:java="http://jcp.org/en/jsr/detail?id=270" xmlns:model="http://www.omg.org/spec/BPMN/20100524/MODEL" xsi:schemaLocation="schemaLocation http://www.omg.org/spec/BPMN/20100524/MODEL schemas/BPMN20.xsd" exporter="BonitaSoft" exporterVersion="6.3.2" expressionLanguage="http://groovy.codehaus.org/" targetNamespace="http://bonitasoft.com/_S-RNULoKEeSMT97jFYSl6w">
  <model:collaboration id="_S-RNULoKEeSMT97jFYSl6w">
    <model:participant id="_oLp0wMd2EeSLtJzXL0P0Yg" name="Processo de Inscrição em Concurso Online" processRef="_TrrF4LoKEeSMT97jFYSl6w"/>
    <model:participant id="_Uh-bwLoKEeSMT97jFYSl6w" name="Employee actor">
      <model:documentation>Este é um exemplo de ator que é mapeado para qualquer usuário ACME</model:documentation>
    </model:participant>
    <model:participant id="_oQLIYMd2EeSLtJzXL0P0Yg" name="Status Inscrição" processRef="__ATeQLqyEeSMT97jFYSl6w"/>
    <model:participant id="__VhKMLq7EeSMT97jFYSl6w" name="Ator1"/>
  </model:collaboration>
  <model:process id="_TrrF4LoKEeSMT97jFYSl6w" name="Processo de Inscrição em Concurso Online">
    <model:ioSpecification id="_oMOcgMd2EeSLtJzXL0P0Yg">
      <model:dataInput id="_oMQRsMd2EeSLtJzXL0P0Yg" itemSubjectRef="_hkAgQMJxEeSFtLb6dnxCew"/>
      <model:dataInput id="_oOKWMcd2EeSLtJzXL0P0Yg" itemSubjectRef="_B8gxQMJ1EeSFtLb6dnxCew"/>
      <model:inputSet id="_oMRf0Md2EeSLtJzXL0P0Yg">
        <model:dataInputRefs>_oMQRsMd2EeSLtJzXL0P0Yg</model:dataInputRefs>
      </model:inputSet>
      <model:inputSet id="_oOKWMsd2EeSLtJzXL0P0Yg">
        <model:dataInputRefs>_oOKWMcd2EeSLtJzXL0P0Yg</model:dataInputRefs>
      </model:inputSet>
      <model:outputSet id="_oOTgIMd2EeSLtJzXL0P0Yg"/>
    </model:ioSpecification>
    <model:laneSet id="Processo de Inscrição em Concurso Online_laneSet">
      <model:lane id="_UiagoLoKEeSMT97jFYSl6w" name="Lane - Evento">
        <model:flowNodeRef>_3_RH4LoXEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_2mxZALoZEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_M_VfALoxEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_VxwW4LoxEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_0CfJkMJ4EeSFtLb6dnxCew</model:flowNodeRef>
        <model:flowNodeRef>_cxcc8LodEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_yoqn4LodEeSMT97jFYSl6w</model:flowNodeRef>
      </model:lane>
      <model:lane id="_jzZ7cLorEeSMT97jFYSl6w" name="Lane - Inscrição">
        <model:flowNodeRef>_Ybi6ELolEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_e1AWgLolEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_1O_FsLokEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_bwE30LojEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_nC1CoLocEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_a5nOELocEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_UmXzkLoKEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_U3mGcLoKEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_Bas9wLqrEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_-fXYkLqrEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_vhPFALquEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_AmCCwLqvEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_NypOALqvEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_7-Q44MJuEeSFtLb6dnxCew</model:flowNodeRef>
        <model:flowNodeRef>_OD1-MMJvEeSFtLb6dnxCew</model:flowNodeRef>
        <model:flowNodeRef>_P_kMQLolEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_oASZsMavEeSmLrvVpV5SIw</model:flowNodeRef>
        <model:flowNodeRef>_UUz4IMawEeSmLrvVpV5SIw</model:flowNodeRef>
        <model:flowNodeRef>_qTsKQMawEeSmLrvVpV5SIw</model:flowNodeRef>
      </model:lane>
      <model:lane id="_S_tw0LqkEeSMT97jFYSl6w" name="Lane - Pagamento ">
        <model:flowNodeRef>_m0CxALoiEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_R2Zt4LosEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_aqUUMLokEeSMT97jFYSl6w</model:flowNodeRef>
        <model:flowNodeRef>_pIWEALokEeSMT97jFYSl6w</model:flowNodeRef>
      </model:lane>
    </model:laneSet>
    <model:dataObject id="DataObject_oMMnUMd2EeSLtJzXL0P0Yg_hkAgQMJxEeSFtLb6dnxCew" name="usuario" isCollection="false" itemSubjectRef="_hkAgQMJxEeSFtLb6dnxCew">
      <model:documentation>notificação</model:documentation>
    </model:dataObject>
    <model:dataObject id="DataObject_oOKWMMd2EeSLtJzXL0P0Yg_B8gxQMJ1EeSFtLb6dnxCew" name="cpfValid" isCollection="false" itemSubjectRef="_B8gxQMJ1EeSFtLb6dnxCew"/>
    <model:serviceTask id="_3_RH4LoXEeSMT97jFYSl6w" name="concurso"/>
    <model:serviceTask id="_2mxZALoZEeSMT97jFYSl6w" name="cargo"/>
    <model:task id="_M_VfALoxEeSMT97jFYSl6w" name="Verificar Concurso"/>
    <model:task id="_VxwW4LoxEeSMT97jFYSl6w" name="Verificar Cargo"/>
    <model:parallelGateway id="_0CfJkMJ4EeSFtLb6dnxCew" name="Desvio 1"/>
    <model:task id="_cxcc8LodEeSMT97jFYSl6w" name="Verificar se o candidato já possui inscrição"/>
    <model:serviceTask id="_yoqn4LodEeSMT97jFYSl6w" name="pessoa"/>
    <model:intermediateThrowEvent id="_Ybi6ELolEeSMT97jFYSl6w" name="notificarCandidato">
      <model:messageEventDefinition id="mensagem"/>
      <model:eventDefinitionRef>mensagem</model:eventDefinitionRef>
    </model:intermediateThrowEvent>
    <model:endEvent id="_e1AWgLolEeSMT97jFYSl6w" name="Fim2"/>
    <model:task id="_1O_FsLokEeSMT97jFYSl6w" name="Realizar Inscrição"/>
    <model:endEvent id="_bwE30LojEeSMT97jFYSl6w" name="Fim1"/>
    <model:serviceTask id="_nC1CoLocEeSMT97jFYSl6w" name="Cpf"/>
    <model:serviceTask id="_a5nOELocEeSMT97jFYSl6w" name="cep">
      <model:ioSpecification id="_oPyt5sd2EeSLtJzXL0P0Yg">
        <model:dataInput id="_oPyt58d2EeSLtJzXL0P0Yg" itemSubjectRef="_dXp_IMJyEeSFtLb6dnxCew"/>
        <model:dataInput id="_oPyt6sd2EeSLtJzXL0P0Yg" itemSubjectRef="_pg6P8MJyEeSFtLb6dnxCew"/>
        <model:inputSet id="_oPyt6Md2EeSLtJzXL0P0Yg">
          <model:dataInputRefs>_oPyt58d2EeSLtJzXL0P0Yg</model:dataInputRefs>
        </model:inputSet>
        <model:inputSet id="_oPyt68d2EeSLtJzXL0P0Yg">
          <model:dataInputRefs>_oPyt6sd2EeSLtJzXL0P0Yg</model:dataInputRefs>
        </model:inputSet>
      </model:ioSpecification>
      <model:dataInputAssociation id="_oPzU8Md2EeSLtJzXL0P0Yg">
        <model:targetRef>_oPyt6sd2EeSLtJzXL0P0Yg</model:targetRef>
        <model:assignment>
          <model:from xsi:type="model:tFormalExpression" id="_oPzU8sd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.String" language="http://www.w3.org/1999/XPath">01991968183</model:from>
          <model:to xsi:type="model:tFormalExpression" id="_oPzU8cd2EeSLtJzXL0P0Yg">_oPyt6sd2EeSLtJzXL0P0Yg</model:to>
        </model:assignment>
      </model:dataInputAssociation>
    </model:serviceTask>
    <model:dataObject id="DataObject_oPyt5cd2EeSLtJzXL0P0Yg_dXp_IMJyEeSFtLb6dnxCew" name="serviçoCep" isCollection="false" itemSubjectRef="_dXp_IMJyEeSFtLb6dnxCew">
      <model:documentation>cep</model:documentation>
    </model:dataObject>
    <model:dataObject id="DataObject_oPyt6cd2EeSLtJzXL0P0Yg_pg6P8MJyEeSFtLb6dnxCew" name="valorcep" isCollection="false" itemSubjectRef="_pg6P8MJyEeSFtLb6dnxCew">
      <model:documentation>cep</model:documentation>
    </model:dataObject>
    <model:userTask id="_UmXzkLoKEeSMT97jFYSl6w" name="Preencher Dados">
      <model:ioSpecification id="_oPzU9cd2EeSLtJzXL0P0Yg">
        <model:dataInput id="_oPzU9sd2EeSLtJzXL0P0Yg" itemSubjectRef="_CCehQMJzEeSFtLb6dnxCew"/>
        <model:dataInput id="_oPzU_Md2EeSLtJzXL0P0Yg" itemSubjectRef="_KDhmkMJzEeSFtLb6dnxCew"/>
        <model:inputSet id="_oPzU98d2EeSLtJzXL0P0Yg">
          <model:dataInputRefs>_oPzU9sd2EeSLtJzXL0P0Yg</model:dataInputRefs>
        </model:inputSet>
        <model:inputSet id="_oPzU_cd2EeSLtJzXL0P0Yg">
          <model:dataInputRefs>_oPzU_Md2EeSLtJzXL0P0Yg</model:dataInputRefs>
        </model:inputSet>
      </model:ioSpecification>
      <model:dataInputAssociation id="_oPzU-Md2EeSLtJzXL0P0Yg">
        <model:targetRef>_oPzU9sd2EeSLtJzXL0P0Yg</model:targetRef>
        <model:assignment>
          <model:from xsi:type="model:tFormalExpression" id="_oPzU-sd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.String" language="http://www.w3.org/1999/XPath">91989374131</model:from>
          <model:to xsi:type="model:tFormalExpression" id="_oPzU-cd2EeSLtJzXL0P0Yg">_oPzU9sd2EeSLtJzXL0P0Yg</model:to>
        </model:assignment>
      </model:dataInputAssociation>
      <model:dataInputAssociation id="_oPzU_sd2EeSLtJzXL0P0Yg">
        <model:targetRef>_oPzU_Md2EeSLtJzXL0P0Yg</model:targetRef>
        <model:assignment>
          <model:from xsi:type="model:tFormalExpression" id="_oPzVAMd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.String" language="http://www.w3.org/1999/XPath">105050220</model:from>
          <model:to xsi:type="model:tFormalExpression" id="_oPzU_8d2EeSLtJzXL0P0Yg">_oPzU_Md2EeSLtJzXL0P0Yg</model:to>
        </model:assignment>
      </model:dataInputAssociation>
    </model:userTask>
    <model:dataObject id="DataObject_oPzU9Md2EeSLtJzXL0P0Yg_CCehQMJzEeSFtLb6dnxCew" name="cpf" isCollection="false" itemSubjectRef="_CCehQMJzEeSFtLb6dnxCew"/>
    <model:dataObject id="DataObject_oPzU-8d2EeSLtJzXL0P0Yg_KDhmkMJzEeSFtLb6dnxCew" name="cpfValido" isCollection="false" itemSubjectRef="_KDhmkMJzEeSFtLb6dnxCew">
      <model:documentation>cpf</model:documentation>
    </model:dataObject>
    <model:startEvent id="_U3mGcLoKEeSMT97jFYSl6w" name="Iniciar1"/>
    <model:task id="_Bas9wLqrEeSMT97jFYSl6w" name="preencher dados automatico">
      <model:ioSpecification id="_oPz8Asd2EeSLtJzXL0P0Yg">
        <model:dataInput id="_oPz8A8d2EeSLtJzXL0P0Yg" itemSubjectRef="_W5_YIMJyEeSFtLb6dnxCew"/>
        <model:dataInput id="_oP0jEcd2EeSLtJzXL0P0Yg" itemSubjectRef="_0N1ssMJyEeSFtLb6dnxCew"/>
        <model:inputSet id="_oPz8BMd2EeSLtJzXL0P0Yg">
          <model:dataInputRefs>_oPz8A8d2EeSLtJzXL0P0Yg</model:dataInputRefs>
        </model:inputSet>
        <model:inputSet id="_oP0jEsd2EeSLtJzXL0P0Yg">
          <model:dataInputRefs>_oP0jEcd2EeSLtJzXL0P0Yg</model:dataInputRefs>
        </model:inputSet>
      </model:ioSpecification>
      <model:dataInputAssociation id="_oP0jE8d2EeSLtJzXL0P0Yg">
        <model:targetRef>_oP0jEcd2EeSLtJzXL0P0Yg</model:targetRef>
        <model:assignment>
          <model:from xsi:type="model:tFormalExpression" id="_oP0jFcd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.String" language="http://www.w3.org/1999/XPath">01991968183</model:from>
          <model:to xsi:type="model:tFormalExpression" id="_oP0jFMd2EeSLtJzXL0P0Yg">_oP0jEcd2EeSLtJzXL0P0Yg</model:to>
        </model:assignment>
      </model:dataInputAssociation>
    </model:task>
    <model:dataObject id="DataObject_oPz8Acd2EeSLtJzXL0P0Yg_W5_YIMJyEeSFtLb6dnxCew" name="cep" isCollection="false" itemSubjectRef="_W5_YIMJyEeSFtLb6dnxCew">
      <model:documentation>cep</model:documentation>
    </model:dataObject>
    <model:dataObject id="DataObject_oP0jEMd2EeSLtJzXL0P0Yg_0N1ssMJyEeSFtLb6dnxCew" name="valorcep" isCollection="false" itemSubjectRef="_0N1ssMJyEeSFtLb6dnxCew">
      <model:documentation>cep</model:documentation>
    </model:dataObject>
    <model:task id="_-fXYkLqrEeSMT97jFYSl6w" name="Validar Dados"/>
    <model:serviceTask id="_vhPFALquEeSMT97jFYSl6w" name="inscricao"/>
    <model:userTask id="_AmCCwLqvEeSMT97jFYSl6w" name="Selecionar evento"/>
    <model:userTask id="_NypOALqvEeSMT97jFYSl6w" name="Preencher CPF"/>
    <model:inclusiveGateway id="_7-Q44MJuEeSFtLb6dnxCew" name="CPF validos?"/>
    <model:inclusiveGateway id="_OD1-MMJvEeSFtLb6dnxCew" name="Candidato já inscrito?"/>
    <model:task id="_P_kMQLolEeSMT97jFYSl6w" name="Enviar mensagem com numero de inscrição">
      <model:ioSpecification id="_oP1KIcd2EeSLtJzXL0P0Yg">
        <model:dataInput id="_oP1KIsd2EeSLtJzXL0P0Yg" itemSubjectRef="_A_GqoMJxEeSFtLb6dnxCew"/>
        <model:dataInput id="_oP1KJcd2EeSLtJzXL0P0Yg" itemSubjectRef="_FEnugMJxEeSFtLb6dnxCew"/>
        <model:inputSet id="_oP1KI8d2EeSLtJzXL0P0Yg">
          <model:dataInputRefs>_oP1KIsd2EeSLtJzXL0P0Yg</model:dataInputRefs>
        </model:inputSet>
        <model:inputSet id="_oP1KJsd2EeSLtJzXL0P0Yg">
          <model:dataInputRefs>_oP1KJcd2EeSLtJzXL0P0Yg</model:dataInputRefs>
        </model:inputSet>
      </model:ioSpecification>
    </model:task>
    <model:dataObject id="DataObject_oP1KIMd2EeSLtJzXL0P0Yg_A_GqoMJxEeSFtLb6dnxCew" name="hostEmail" isCollection="false" itemSubjectRef="_A_GqoMJxEeSFtLb6dnxCew">
      <model:documentation>email</model:documentation>
    </model:dataObject>
    <model:dataObject id="DataObject_oP1KJMd2EeSLtJzXL0P0Yg_FEnugMJxEeSFtLb6dnxCew" name="senha" isCollection="false" itemSubjectRef="_FEnugMJxEeSFtLb6dnxCew">
      <model:documentation>123456</model:documentation>
    </model:dataObject>
    <model:task id="_oASZsMavEeSmLrvVpV5SIw" name="Notificar candidato"/>
    <model:inclusiveGateway id="_UUz4IMawEeSmLrvVpV5SIw" name="Desvios1"/>
    <model:parallelGateway id="_qTsKQMawEeSmLrvVpV5SIw" name="Desvios2"/>
    <model:serviceTask id="_m0CxALoiEeSMT97jFYSl6w" name="criarPedidoPagamento"/>
    <model:callActivity id="_R2Zt4LosEeSMT97jFYSl6w" name="Iniciar Pagamento">
      <model:ioSpecification id="_oP2YQcd2EeSLtJzXL0P0Yg">
        <model:dataInput id="_oP2YQsd2EeSLtJzXL0P0Yg" itemSubjectRef="__d6sEMJtEeSFtLb6dnxCew"/>
        <model:inputSet id="_oP2YQ8d2EeSLtJzXL0P0Yg">
          <model:dataInputRefs>_oP2YQsd2EeSLtJzXL0P0Yg</model:dataInputRefs>
        </model:inputSet>
      </model:ioSpecification>
      <model:dataInputAssociation id="_oP1xMMd2EeSLtJzXL0P0Yg"/>
      <model:dataOutputAssociation id="_oP1xMcd2EeSLtJzXL0P0Yg"/>
    </model:callActivity>
    <model:dataObject id="DataObject_oP2YQMd2EeSLtJzXL0P0Yg__d6sEMJtEeSFtLb6dnxCew" name="statusInscrição" isCollection="false" itemSubjectRef="__d6sEMJtEeSFtLb6dnxCew"/>
    <model:serviceTask id="_aqUUMLokEeSMT97jFYSl6w" name="verificar-pagamento"/>
    <model:inclusiveGateway id="_pIWEALokEeSMT97jFYSl6w" name="Pagamento efetuado com sucesso?"/>
    <model:sequenceFlow id="_U8qzsLoKEeSMT97jFYSl6w" name="" sourceRef="_U3mGcLoKEeSMT97jFYSl6w" targetRef="_UmXzkLoKEeSMT97jFYSl6w"/>
    <model:sequenceFlow id="_Gt1w8LofEeSMT97jFYSl6w" name="Sim" sourceRef="_7-Q44MJuEeSFtLb6dnxCew" targetRef="_AmCCwLqvEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQClgMd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_goT5cLogEeSMT97jFYSl6w" name="" sourceRef="_-fXYkLqrEeSMT97jFYSl6w" targetRef="_nC1CoLocEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQDMkMd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_JM_CALohEeSMT97jFYSl6w" name="" sourceRef="_cxcc8LodEeSMT97jFYSl6w" targetRef="_yoqn4LodEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQDzoMd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_6f20ULoiEeSMT97jFYSl6w" name="Não" sourceRef="_OD1-MMJvEeSFtLb6dnxCew" targetRef="_1O_FsLokEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQDzocd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="__erewLoiEeSMT97jFYSl6w" name="" sourceRef="_R2Zt4LosEeSMT97jFYSl6w" targetRef="_m0CxALoiEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQEasMd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_aqZzwLokEeSMT97jFYSl6w" name="" sourceRef="_R2Zt4LosEeSMT97jFYSl6w" targetRef="_aqUUMLokEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQFBwMd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_nIo2ELokEeSMT97jFYSl6w" name="" sourceRef="_aqUUMLokEeSMT97jFYSl6w" targetRef="_pIWEALokEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQFBwcd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_wqyhwLokEeSMT97jFYSl6w" name="Sim" sourceRef="_pIWEALokEeSMT97jFYSl6w" targetRef="_P_kMQLolEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQFo0Md2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_AQWhYLolEeSMT97jFYSl6w" name="Não" sourceRef="_pIWEALokEeSMT97jFYSl6w" targetRef="_aqUUMLokEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQGP4Md2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_fioRgLolEeSMT97jFYSl6w" name="" sourceRef="_Ybi6ELolEeSMT97jFYSl6w" targetRef="_e1AWgLolEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQG28Md2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_wuITMLowEeSMT97jFYSl6w" name="Não" sourceRef="_7-Q44MJuEeSFtLb6dnxCew" targetRef="_NypOALqvEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQG28cd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_Q8FBYLoxEeSMT97jFYSl6w" name="" sourceRef="_M_VfALoxEeSMT97jFYSl6w" targetRef="_3_RH4LoXEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQG28sd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_SQOw4LoxEeSMT97jFYSl6w" name="" sourceRef="_0CfJkMJ4EeSFtLb6dnxCew" targetRef="_M_VfALoxEeSMT97jFYSl6w"/>
    <model:sequenceFlow id="_ZZwYULoxEeSMT97jFYSl6w" name="" sourceRef="_0CfJkMJ4EeSFtLb6dnxCew" targetRef="_VxwW4LoxEeSMT97jFYSl6w"/>
    <model:sequenceFlow id="_cXRSULoxEeSMT97jFYSl6w" name="" sourceRef="_VxwW4LoxEeSMT97jFYSl6w" targetRef="_2mxZALoZEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQHeAMd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_9yxGYLqtEeSMT97jFYSl6w" name="" sourceRef="_-fXYkLqrEeSMT97jFYSl6w" targetRef="_7-Q44MJuEeSFtLb6dnxCew">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQHeAcd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_OJe2ILquEeSMT97jFYSl6w" name="" sourceRef="_Bas9wLqrEeSMT97jFYSl6w" targetRef="_NypOALqvEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQHeAsd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_PYmUoLquEeSMT97jFYSl6w" name="" sourceRef="_Bas9wLqrEeSMT97jFYSl6w" targetRef="_a5nOELocEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQIFEMd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_vhUkkLquEeSMT97jFYSl6w" name="" sourceRef="_1O_FsLokEeSMT97jFYSl6w" targetRef="_vhPFALquEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQIFEcd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_Uq104LqvEeSMT97jFYSl6w" name="" sourceRef="_NypOALqvEeSMT97jFYSl6w" targetRef="_-fXYkLqrEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQIFEsd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_mtsEYLqxEeSMT97jFYSl6w" name="Sim" sourceRef="_OD1-MMJvEeSFtLb6dnxCew" targetRef="_bwE30LojEeSMT97jFYSl6w"/>
    <model:sequenceFlow id="_aER2ELwgEeSMT97jFYSl6w" name="" sourceRef="_UmXzkLoKEeSMT97jFYSl6w" targetRef="_Bas9wLqrEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQIsIMd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_HrB3kL51EeSMT97jFYSl6w" name="" sourceRef="_AmCCwLqvEeSMT97jFYSl6w" targetRef="_0CfJkMJ4EeSFtLb6dnxCew"/>
    <model:sequenceFlow id="_xD1CkMOVEeSiM9N9Fpv2rw" name="" sourceRef="_VxwW4LoxEeSMT97jFYSl6w" targetRef="_cxcc8LodEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQIsIcd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_xerykMOVEeSiM9N9Fpv2rw" name="" sourceRef="_M_VfALoxEeSMT97jFYSl6w" targetRef="_cxcc8LodEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQIsIsd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_AGyEYMOWEeSiM9N9Fpv2rw" name="" sourceRef="_cxcc8LodEeSMT97jFYSl6w" targetRef="_OD1-MMJvEeSFtLb6dnxCew">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQJTMMd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_U53gEMZ7EeSmLrvVpV5SIw" name="" sourceRef="_qTsKQMawEeSmLrvVpV5SIw" targetRef="_R2Zt4LosEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQJTMcd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_7ToIEMauEeSmLrvVpV5SIw" name="" sourceRef="_P_kMQLolEeSMT97jFYSl6w" targetRef="_UUz4IMawEeSmLrvVpV5SIw">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQJTMsd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_T3RAgMawEeSmLrvVpV5SIw" name="" sourceRef="_oASZsMavEeSmLrvVpV5SIw" targetRef="_UUz4IMawEeSmLrvVpV5SIw">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQJ6QMd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_W6EDIMawEeSmLrvVpV5SIw" name="" sourceRef="_UUz4IMawEeSmLrvVpV5SIw" targetRef="_Ybi6ELolEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQJ6Qcd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_qT0tIMawEeSmLrvVpV5SIw" name="" sourceRef="_1O_FsLokEeSMT97jFYSl6w" targetRef="_qTsKQMawEeSmLrvVpV5SIw"/>
    <model:sequenceFlow id="_1yGHQMawEeSmLrvVpV5SIw" name="" sourceRef="_qTsKQMawEeSmLrvVpV5SIw" targetRef="_oASZsMavEeSmLrvVpV5SIw"/>
  </model:process>
  <model:itemDefinition id="_hkAgQMJxEeSFtLb6dnxCew" structureRef="java:java.lang.String">
    <model:documentation>notificação</model:documentation>
  </model:itemDefinition>
  <model:itemDefinition id="_B8gxQMJ1EeSFtLb6dnxCew" structureRef="java:java.lang.String"/>
  <model:itemDefinition id="_dXp_IMJyEeSFtLb6dnxCew" structureRef="java:java.lang.String">
    <model:documentation>cep</model:documentation>
  </model:itemDefinition>
  <model:itemDefinition id="_pg6P8MJyEeSFtLb6dnxCew" structureRef="java:java.lang.String">
    <model:documentation>cep</model:documentation>
  </model:itemDefinition>
  <model:itemDefinition id="_CCehQMJzEeSFtLb6dnxCew" structureRef="java:java.lang.String"/>
  <model:itemDefinition id="_KDhmkMJzEeSFtLb6dnxCew" structureRef="java:java.lang.String">
    <model:documentation>cpf</model:documentation>
  </model:itemDefinition>
  <model:itemDefinition id="_W5_YIMJyEeSFtLb6dnxCew" structureRef="java:java.lang.String">
    <model:documentation>cep</model:documentation>
  </model:itemDefinition>
  <model:itemDefinition id="_0N1ssMJyEeSFtLb6dnxCew" structureRef="java:java.lang.String">
    <model:documentation>cep</model:documentation>
  </model:itemDefinition>
  <model:itemDefinition id="_A_GqoMJxEeSFtLb6dnxCew" structureRef="java:java.lang.String">
    <model:documentation>email</model:documentation>
  </model:itemDefinition>
  <model:itemDefinition id="_FEnugMJxEeSFtLb6dnxCew" structureRef="java:java.lang.String">
    <model:documentation>123456</model:documentation>
  </model:itemDefinition>
  <model:itemDefinition id="__d6sEMJtEeSFtLb6dnxCew" structureRef="java:java.lang.String"/>
  <model:process id="__ATeQLqyEeSMT97jFYSl6w" name="Status Inscrição">
    <model:ioSpecification id="_oQLIYsd2EeSLtJzXL0P0Yg">
      <model:inputSet id="_oQLIY8d2EeSLtJzXL0P0Yg"/>
      <model:outputSet id="_oQLIZMd2EeSLtJzXL0P0Yg"/>
    </model:ioSpecification>
    <model:startEvent id="_KhGA4LqzEeSMT97jFYSl6w" name="Iniciar2"/>
    <model:userTask id="_MNfRQLqzEeSMT97jFYSl6w" name="Fornecer numero de inscrição">
      <model:performer id="_oQM9kMd2EeSLtJzXL0P0Yg">
        <model:resourceRef>__VhKMLq7EeSMT97jFYSl6w</model:resourceRef>
      </model:performer>
    </model:userTask>
    <model:serviceTask id="_aarPELq7EeSMT97jFYSl6w" name="ConsultarStatusPagamento"/>
    <model:task id="_r0_J0Lq7EeSMT97jFYSl6w" name="Tela Status inscrição"/>
    <model:endEvent id="_0DwiELq7EeSMT97jFYSl6w" name="Fim3"/>
    <model:inclusiveGateway id="_1YVtwMJuEeSFtLb6dnxCew" name="Numero de inscrição valido?"/>
    <model:sequenceFlow id="_Lunj8LqzEeSMT97jFYSl6w" name="" sourceRef="_KhGA4LqzEeSMT97jFYSl6w" targetRef="_MNfRQLqzEeSMT97jFYSl6w"/>
    <model:sequenceFlow id="_aayj0Lq7EeSMT97jFYSl6w" name="" sourceRef="_MNfRQLqzEeSMT97jFYSl6w" targetRef="_aarPELq7EeSMT97jFYSl6w"/>
    <model:sequenceFlow id="_iQJ9kLq7EeSMT97jFYSl6w" name="" sourceRef="_aarPELq7EeSMT97jFYSl6w" targetRef="_1YVtwMJuEeSFtLb6dnxCew"/>
    <model:sequenceFlow id="_pgKngLq7EeSMT97jFYSl6w" name="Sim" sourceRef="_1YVtwMJuEeSFtLb6dnxCew" targetRef="_r0_J0Lq7EeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQNkoMd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_xDFmYLq7EeSMT97jFYSl6w" name="Não" sourceRef="_1YVtwMJuEeSFtLb6dnxCew" targetRef="_MNfRQLqzEeSMT97jFYSl6w">
      <model:conditionExpression xsi:type="model:tFormalExpression" id="_oQNkocd2EeSLtJzXL0P0Yg" evaluatesToTypeRef="java:java.lang.Boolean" language="http://www.w3.org/1999/XPath"></model:conditionExpression>
    </model:sequenceFlow>
    <model:sequenceFlow id="_0D1akLq7EeSMT97jFYSl6w" name="" sourceRef="_r0_J0Lq7EeSMT97jFYSl6w" targetRef="_0DwiELq7EeSMT97jFYSl6w"/>
  </model:process>
  <di:BPMNDiagram name="MeuDiagrama2">
    <di:BPMNPlane id="plane__S-RNULoKEeSMT97jFYSl6w" bpmnElement="_S-RNULoKEeSMT97jFYSl6w">
      <di:BPMNShape id="_T-la0LoKEeSMT97jFYSl6w" bpmnElement="_TrrF4LoKEeSMT97jFYSl6w" isHorizontal="true">
        <dc:Bounds height="1105.0" width="1858.0" x="30.0" y="30.0"/>
        <di:BPMNLabel id="_oL2pEcd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_UihOULoKEeSMT97jFYSl6w" bpmnElement="_UiagoLoKEeSMT97jFYSl6w" isHorizontal="true">
        <dc:Bounds height="410.0" width="1880.0" x="48.0" y="30.0"/>
        <di:BPMNLabel id="_oOa04Md2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_3_ULMLoXEeSMT97jFYSl6w" bpmnElement="_3_RH4LoXEeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="952.0" y="322.0"/>
        <di:BPMNLabel id="_oPvqkMd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_2m0cULoZEeSMT97jFYSl6w" bpmnElement="_2mxZALoZEeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="952.0" y="168.0"/>
        <di:BPMNLabel id="_oPvqkcd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_M_YiULoxEeSMT97jFYSl6w" bpmnElement="_M_VfALoxEeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="947.0" y="252.0"/>
        <di:BPMNLabel id="_oPvqksd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_VxzaMLoxEeSMT97jFYSl6w" bpmnElement="_VxwW4LoxEeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="946.0" y="98.0"/>
        <di:BPMNLabel id="_oPvqk8d2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_0CkCEMJ4EeSFtLb6dnxCew" bpmnElement="_0CfJkMJ4EeSFtLb6dnxCew">
        <dc:Bounds height="43.0" width="43.0" x="812.0" y="191.0"/>
        <di:BPMNLabel id="_oPwRoMd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_cxdrELodEeSMT97jFYSl6w" bpmnElement="_cxcc8LodEeSMT97jFYSl6w">
        <dc:Bounds height="60.0" width="120.0" x="1162.0" y="164.0"/>
        <di:BPMNLabel id="_oPwRocd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_yor2ALodEeSMT97jFYSl6w" bpmnElement="_yoqn4LodEeSMT97jFYSl6w">
        <dc:Bounds height="60.0" width="120.0" x="1162.0" y="280.0"/>
        <di:BPMNLabel id="_oPwRosd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_jzeM4LorEeSMT97jFYSl6w" bpmnElement="_jzZ7cLorEeSMT97jFYSl6w" isHorizontal="true">
        <dc:Bounds height="386.0" width="1880.0" x="48.0" y="440.0"/>
        <di:BPMNLabel id="_oPwRo8d2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_YbkvQLolEeSMT97jFYSl6w" bpmnElement="_Ybi6ELolEeSMT97jFYSl6w">
        <dc:Bounds height="30.0" width="30.0" x="1722.0" y="611.0"/>
        <di:BPMNLabel id="_oPyt4Md2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_e1CLsLolEeSMT97jFYSl6w" bpmnElement="_e1AWgLolEeSMT97jFYSl6w">
        <dc:Bounds height="30.0" width="30.0" x="1778.0" y="498.0"/>
        <di:BPMNLabel id="_oPyt4cd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_1O_sybokEeSMT97jFYSl6w" bpmnElement="_1O_FsLokEeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="1064.0" y="601.0"/>
        <di:BPMNLabel id="_oPyt4sd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_bwGF8LojEeSMT97jFYSl6w" bpmnElement="_bwE30LojEeSMT97jFYSl6w">
        <dc:Bounds height="30.0" width="30.0" x="1526.0" y="490.0"/>
        <di:BPMNLabel id="_oPyt48d2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_nC4F8LocEeSMT97jFYSl6w" bpmnElement="_nC1CoLocEeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="630.0" y="677.0"/>
        <di:BPMNLabel id="_oPyt5Md2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_a5n1ILocEeSMT97jFYSl6w" bpmnElement="_a5nOELocEeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="318.0" y="677.0"/>
        <di:BPMNLabel id="_oPzU88d2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_UnRLcLoKEeSMT97jFYSl6w" bpmnElement="_UmXzkLoKEeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="168.0" y="591.0"/>
        <di:BPMNLabel id="_oPzVAcd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_U31XALoKEeSMT97jFYSl6w" bpmnElement="_U3mGcLoKEeSMT97jFYSl6w">
        <dc:Bounds height="30.0" width="30.0" x="84.0" y="598.0"/>
        <di:BPMNLabel id="_oPz8AMd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_BawBELqrEeSMT97jFYSl6w" bpmnElement="_Bas9wLqrEeSMT97jFYSl6w">
        <dc:Bounds height="60.0" width="120.0" x="308.0" y="586.0"/>
        <di:BPMNLabel id="_oP0jFsd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_-fab4LqrEeSMT97jFYSl6w" bpmnElement="_-fXYkLqrEeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="629.0" y="593.0"/>
        <di:BPMNLabel id="_oP0jF8d2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_vhQ6MLquEeSMT97jFYSl6w" bpmnElement="_vhPFALquEeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="1064.0" y="686.0"/>
        <di:BPMNLabel id="_oP0jGMd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_AmDQ4LqvEeSMT97jFYSl6w" bpmnElement="_AmCCwLqvEeSMT97jFYSl6w">
        <dc:Bounds height="60.0" width="120.0" x="868.0" y="474.0"/>
        <di:BPMNLabel id="_oP0jGcd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_Nys4YLqvEeSMT97jFYSl6w" bpmnElement="_NypOALqvEeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="475.0" y="593.0"/>
        <di:BPMNLabel id="_oP0jGsd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_7-SuEMJuEeSFtLb6dnxCew" bpmnElement="_7-Q44MJuEeSFtLb6dnxCew">
        <dc:Bounds height="43.0" width="43.0" x="742.0" y="522.0"/>
        <di:BPMNLabel id="_oP0jG8d2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_OD3MU8JvEeSFtLb6dnxCew" bpmnElement="_OD1-MMJvEeSFtLb6dnxCew">
        <dc:Bounds height="43.0" width="43.0" x="1358.0" y="483.0"/>
        <di:BPMNLabel id="_oP0jHMd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_P_nPkLolEeSMT97jFYSl6w" bpmnElement="_P_kMQLolEeSMT97jFYSl6w">
        <dc:Bounds height="59.0" width="118.0" x="1349.0" y="686.0"/>
        <di:BPMNLabel id="_oP1KJ8d2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_oAU1-MavEeSmLrvVpV5SIw" bpmnElement="_oASZsMavEeSmLrvVpV5SIw">
        <dc:Bounds height="60.0" width="120.0" x="1348.0" y="603.0"/>
        <di:BPMNLabel id="_oP1KKMd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_UU27csawEeSmLrvVpV5SIw" bpmnElement="_UUz4IMawEeSmLrvVpV5SIw">
        <dc:Bounds height="43.0" width="43.0" x="1568.0" y="604.0"/>
        <di:BPMNLabel id="_oP1KKcd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_qTvNkMawEeSmLrvVpV5SIw" bpmnElement="_qTsKQMawEeSmLrvVpV5SIw">
        <dc:Bounds height="43.0" width="43.0" x="1218.0" y="611.0"/>
        <di:BPMNLabel id="_oP1KKsd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_S_vmALqkEeSMT97jFYSl6w" bpmnElement="_S_tw0LqkEeSMT97jFYSl6w" isHorizontal="true">
        <dc:Bounds height="309.0" width="1880.0" x="48.0" y="826.0"/>
        <di:BPMNLabel id="_oP1KK8d2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_m0F0ULoiEeSMT97jFYSl6w" bpmnElement="_m0CxALoiEeSMT97jFYSl6w">
        <dc:Bounds height="61.0" width="122.0" x="979.0" y="966.0"/>
        <di:BPMNLabel id="_oP1KLMd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_R2a8ALosEeSMT97jFYSl6w" bpmnElement="_R2Zt4LosEeSMT97jFYSl6w">
        <dc:Bounds height="60.0" width="120.0" x="980.0" y="854.0"/>
        <di:BPMNLabel id="_oP2YRMd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_aqWJYLokEeSMT97jFYSl6w" bpmnElement="_aqUUMLokEeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="1190.0" y="864.0"/>
        <di:BPMNLabel id="_oP2YRcd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_pIXSILokEeSMT97jFYSl6w" bpmnElement="_pIWEALokEeSMT97jFYSl6w">
        <dc:Bounds height="43.0" width="43.0" x="1386.0" y="854.0"/>
        <di:BPMNLabel id="_oP2YRsd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNEdge id="_U8tP8LoKEeSMT97jFYSl6w" bpmnElement="_U8qzsLoKEeSMT97jFYSl6w">
        <di_1:waypoint x="113.0" y="614.0"/>
        <di_1:waypoint x="168.0" y="614.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_Gt3mILofEeSMT97jFYSl6w" bpmnElement="_Gt1w8LofEeSMT97jFYSl6w">
        <di_1:waypoint x="765.0" y="524.0"/>
        <di_1:waypoint x="868.0" y="524.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_goVuoLogEeSMT97jFYSl6w" bpmnElement="_goT5cLogEeSMT97jFYSl6w">
        <di_1:waypoint x="676.0" y="643.0"/>
        <di_1:waypoint x="676.0" y="677.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_JNA3MLohEeSMT97jFYSl6w" bpmnElement="_JM_CALohEeSMT97jFYSl6w">
        <di_1:waypoint x="1224.0" y="224.0"/>
        <di_1:waypoint x="1224.0" y="280.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_6f4CcLoiEeSMT97jFYSl6w" bpmnElement="_6f20ULoiEeSMT97jFYSl6w">
        <di_1:waypoint x="1364.0" y="498.0"/>
        <di_1:waypoint x="1113.0" y="498.0"/>
        <di_1:waypoint x="1113.0" y="601.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="__etT8LoiEeSMT97jFYSl6w" bpmnElement="__erewLoiEeSMT97jFYSl6w">
        <di_1:waypoint x="1047.0" y="914.0"/>
        <di_1:waypoint x="1047.0" y="966.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_aqbB4LokEeSMT97jFYSl6w" bpmnElement="_aqZzwLokEeSMT97jFYSl6w">
        <di_1:waypoint x="1100.0" y="889.0"/>
        <di_1:waypoint x="1190.0" y="889.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_nIpdILokEeSMT97jFYSl6w" bpmnElement="_nIo2ELokEeSMT97jFYSl6w">
        <di_1:waypoint x="1290.0" y="882.0"/>
        <di_1:waypoint x="1392.0" y="882.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_wqzI0rokEeSMT97jFYSl6w" bpmnElement="_wqyhwLokEeSMT97jFYSl6w">
        <di_1:waypoint x="1407.0" y="854.0"/>
        <di_1:waypoint x="1407.0" y="745.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_AQXvgLolEeSMT97jFYSl6w" bpmnElement="_AQWhYLolEeSMT97jFYSl6w">
        <di_1:waypoint x="1412.0" y="891.0"/>
        <di_1:waypoint x="1412.0" y="960.0"/>
        <di_1:waypoint x="1216.0" y="960.0"/>
        <di_1:waypoint x="1216.0" y="914.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_fipfoLolEeSMT97jFYSl6w" bpmnElement="_fioRgLolEeSMT97jFYSl6w">
        <di_1:waypoint x="1750.0" y="632.0"/>
        <di_1:waypoint x="1795.0" y="632.0"/>
        <di_1:waypoint x="1795.0" y="527.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_wuRdILowEeSMT97jFYSl6w" bpmnElement="_wuITMLowEeSMT97jFYSl6w">
        <di_1:waypoint x="757.0" y="558.0"/>
        <di_1:waypoint x="757.0" y="794.0"/>
        <di_1:waypoint x="521.0" y="794.0"/>
        <di_1:waypoint x="521.0" y="643.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_Q8G2kLoxEeSMT97jFYSl6w" bpmnElement="_Q8FBYLoxEeSMT97jFYSl6w">
        <di_1:waypoint x="1030.0" y="302.0"/>
        <di_1:waypoint x="1030.0" y="312.0"/>
        <di_1:waypoint x="1016.0" y="312.0"/>
        <di_1:waypoint x="1016.0" y="322.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_SQQmELoxEeSMT97jFYSl6w" bpmnElement="_SQOw4LoxEeSMT97jFYSl6w">
        <di_1:waypoint x="853.0" y="214.0"/>
        <di_1:waypoint x="886.0" y="214.0"/>
        <di_1:waypoint x="886.0" y="278.0"/>
        <di_1:waypoint x="947.0" y="278.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_ZZyNgLoxEeSMT97jFYSl6w" bpmnElement="_ZZwYULoxEeSMT97jFYSl6w">
        <di_1:waypoint x="848.0" y="206.0"/>
        <di_1:waypoint x="882.0" y="206.0"/>
        <di_1:waypoint x="882.0" y="117.0"/>
        <di_1:waypoint x="946.0" y="117.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_cXSgcLoxEeSMT97jFYSl6w" bpmnElement="_cXRSULoxEeSMT97jFYSl6w">
        <di_1:waypoint x="1000.0" y="148.0"/>
        <di_1:waypoint x="1000.0" y="168.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_9yyUgLqtEeSMT97jFYSl6w" bpmnElement="_9yxGYLqtEeSMT97jFYSl6w">
        <di_1:waypoint x="679.0" y="593.0"/>
        <di_1:waypoint x="679.0" y="514.0"/>
        <di_1:waypoint x="762.0" y="514.0"/>
        <di_1:waypoint x="762.0" y="523.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_OJgEQLquEeSMT97jFYSl6w" bpmnElement="_OJe2ILquEeSMT97jFYSl6w">
        <di_1:waypoint x="428.0" y="613.0"/>
        <di_1:waypoint x="475.0" y="613.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_PYoJ0LquEeSMT97jFYSl6w" bpmnElement="_PYmUoLquEeSMT97jFYSl6w">
        <di_1:waypoint x="368.0" y="646.0"/>
        <di_1:waypoint x="368.0" y="677.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_vhVLoLquEeSMT97jFYSl6w" bpmnElement="_vhUkkLquEeSMT97jFYSl6w">
        <di_1:waypoint x="1114.0" y="651.0"/>
        <di_1:waypoint x="1114.0" y="686.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_Uq3qELqvEeSMT97jFYSl6w" bpmnElement="_Uq104LqvEeSMT97jFYSl6w">
        <di_1:waypoint x="575.0" y="615.0"/>
        <di_1:waypoint x="629.0" y="615.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_mtxj8LqxEeSMT97jFYSl6w" bpmnElement="_mtsEYLqxEeSMT97jFYSl6w">
        <di_1:waypoint x="1400.0" y="505.0"/>
        <di_1:waypoint x="1526.0" y="505.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_aETrQLwgEeSMT97jFYSl6w" bpmnElement="_aER2ELwgEeSMT97jFYSl6w">
        <di_1:waypoint x="268.0" y="614.0"/>
        <di_1:waypoint x="308.0" y="614.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_HrDswL51EeSMT97jFYSl6w" bpmnElement="_HrB3kL51EeSMT97jFYSl6w">
        <di_1:waypoint x="926.0" y="474.0"/>
        <di_1:waypoint x="926.0" y="336.0"/>
        <di_1:waypoint x="841.0" y="336.0"/>
        <di_1:waypoint x="841.0" y="226.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_xE7OwMOVEeSiM9N9Fpv2rw" bpmnElement="_xD1CkMOVEeSiM9N9Fpv2rw">
        <di_1:waypoint x="1046.0" y="122.0"/>
        <di_1:waypoint x="1104.0" y="122.0"/>
        <di_1:waypoint x="1104.0" y="203.0"/>
        <di_1:waypoint x="1162.0" y="203.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_xeuO0MOVEeSiM9N9Fpv2rw" bpmnElement="_xerykMOVEeSiM9N9Fpv2rw">
        <di_1:waypoint x="1047.0" y="280.0"/>
        <di_1:waypoint x="1104.0" y="280.0"/>
        <di_1:waypoint x="1104.0" y="206.0"/>
        <di_1:waypoint x="1162.0" y="206.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_AG0goMOWEeSiM9N9Fpv2rw" bpmnElement="_AGyEYMOWEeSiM9N9Fpv2rw">
        <di_1:waypoint x="1282.0" y="196.0"/>
        <di_1:waypoint x="1378.0" y="196.0"/>
        <di_1:waypoint x="1378.0" y="482.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_U55VQMZ7EeSmLrvVpV5SIw" bpmnElement="_U53gEMZ7EeSmLrvVpV5SIw">
        <di_1:waypoint x="1234.0" y="648.0"/>
        <di_1:waypoint x="1234.0" y="752.0"/>
        <di_1:waypoint x="1026.0" y="752.0"/>
        <di_1:waypoint x="1026.0" y="854.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_7Tp9QMauEeSmLrvVpV5SIw" bpmnElement="_7ToIEMauEeSmLrvVpV5SIw">
        <di_1:waypoint x="1467.0" y="717.0"/>
        <di_1:waypoint x="1589.0" y="717.0"/>
        <di_1:waypoint x="1589.0" y="647.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_T3RnkMawEeSmLrvVpV5SIw" bpmnElement="_T3RAgMawEeSmLrvVpV5SIw">
        <di_1:waypoint x="1468.0" y="625.0"/>
        <di_1:waypoint x="1568.0" y="625.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_W6FRQMawEeSmLrvVpV5SIw" bpmnElement="_W6EDIMawEeSmLrvVpV5SIw">
        <di_1:waypoint x="1610.0" y="626.0"/>
        <di_1:waypoint x="1722.0" y="626.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_qT1UMMawEeSmLrvVpV5SIw" bpmnElement="_qT0tIMawEeSmLrvVpV5SIw">
        <di_1:waypoint x="1164.0" y="629.0"/>
        <di_1:waypoint x="1221.0" y="629.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_1yH8cMawEeSmLrvVpV5SIw" bpmnElement="_1yGHQMawEeSmLrvVpV5SIw">
        <di_1:waypoint x="1261.0" y="632.0"/>
        <di_1:waypoint x="1348.0" y="632.0"/>
      </di:BPMNEdge>
      <di:BPMNShape id="__GRjYLqyEeSMT97jFYSl6w" bpmnElement="__ATeQLqyEeSMT97jFYSl6w" isHorizontal="true">
        <dc:Bounds height="250.0" width="1200.0" x="30.0" y="1155.0"/>
        <di:BPMNLabel id="_oQLIYcd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_KhH2ELqzEeSMT97jFYSl6w" bpmnElement="_KhGA4LqzEeSMT97jFYSl6w">
        <dc:Bounds height="30.0" width="30.0" x="126.0" y="1249.0"/>
        <di:BPMNLabel id="_oQLvcMd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_MNhGcLqzEeSMT97jFYSl6w" bpmnElement="_MNfRQLqzEeSMT97jFYSl6w">
        <dc:Bounds height="60.0" width="120.0" x="210.0" y="1239.0"/>
        <di:BPMNLabel id="_oQM9kcd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_aauSYLq7EeSMT97jFYSl6w" bpmnElement="_aarPELq7EeSMT97jFYSl6w">
        <dc:Bounds height="50.0" width="100.0" x="364.0" y="1239.0"/>
        <di:BPMNLabel id="_oQM9ksd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_r1A_ALq7EeSMT97jFYSl6w" bpmnElement="_r0_J0Lq7EeSMT97jFYSl6w">
        <dc:Bounds height="60.0" width="120.0" x="616.0" y="1249.0"/>
        <di:BPMNLabel id="_oQM9k8d2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_0DxwMLq7EeSMT97jFYSl6w" bpmnElement="_0DwiELq7EeSMT97jFYSl6w">
        <dc:Bounds height="30.0" width="30.0" x="798.0" y="1259.0"/>
        <di:BPMNLabel id="_oQM9lMd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNShape id="_1YXi8MJuEeSFtLb6dnxCew" bpmnElement="_1YVtwMJuEeSFtLb6dnxCew">
        <dc:Bounds height="43.0" width="43.0" x="504.0" y="1242.0"/>
        <di:BPMNLabel id="_oQM9lcd2EeSLtJzXL0P0Yg" labelStyle="_oL2pEMd2EeSLtJzXL0P0Yg"/>
      </di:BPMNShape>
      <di:BPMNEdge id="_LuoLALqzEeSMT97jFYSl6w" bpmnElement="_Lunj8LqzEeSMT97jFYSl6w">
        <di_1:waypoint x="155.0" y="1266.0"/>
        <di_1:waypoint x="210.0" y="1266.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_aazK4Lq7EeSMT97jFYSl6w" bpmnElement="_aayj0Lq7EeSMT97jFYSl6w">
        <di_1:waypoint x="330.0" y="1266.0"/>
        <di_1:waypoint x="364.0" y="1266.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_iQKkorq7EeSMT97jFYSl6w" bpmnElement="_iQJ9kLq7EeSMT97jFYSl6w">
        <di_1:waypoint x="464.0" y="1263.0"/>
        <di_1:waypoint x="504.0" y="1263.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_pgL1oLq7EeSMT97jFYSl6w" bpmnElement="_pgKngLq7EeSMT97jFYSl6w">
        <di_1:waypoint x="539.0" y="1271.0"/>
        <di_1:waypoint x="616.0" y="1271.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_xDG0gLq7EeSMT97jFYSl6w" bpmnElement="_xDFmYLq7EeSMT97jFYSl6w">
        <di_1:waypoint x="530.0" y="1246.0"/>
        <di_1:waypoint x="530.0" y="1178.0"/>
        <di_1:waypoint x="270.0" y="1178.0"/>
        <di_1:waypoint x="270.0" y="1239.0"/>
      </di:BPMNEdge>
      <di:BPMNEdge id="_0D2BoLq7EeSMT97jFYSl6w" bpmnElement="_0D1akLq7EeSMT97jFYSl6w">
        <di_1:waypoint x="736.0" y="1276.0"/>
        <di_1:waypoint x="798.0" y="1276.0"/>
      </di:BPMNEdge>
    </di:BPMNPlane>
    <di:BPMNLabelStyle id="_oL2pEMd2EeSLtJzXL0P0Yg">
      <dc:Font isBold="false" isItalic="false" isStrikeThrough="false" isUnderline="false" name="Lucida Grande" size="9.0"/>
    </di:BPMNLabelStyle>
  </di:BPMNDiagram>
</model:definitions>